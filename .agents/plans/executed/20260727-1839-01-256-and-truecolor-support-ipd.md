# Implementation Plan - 256-color and truecolor support for all color inputs

Status: executed (2026-07-27). Authored RETROACTIVELY: the implementation and its
verification were completed before this IPD was written, at the human's request to record the
work as an executed plan. Added a single `Vistab.resolve_color(value, is_bg)` static method
(`src/vistab.py:1302`) that maps named colors, xterm-256 indices, hex, and `rgb()` specs to the
numeric portion of an SGR code, and routed every color-resolution site through it. Named colors
behave byte-identically; new formats now work through the Python API (all `set_*_style`
methods and theme dicts, via `_compile_style_dict`), the abnormal-state styling, and the CLI
color flags. Added 9 tests (named, 256 index forms, out-of-range, hex, rgb, invalid inputs,
compile-dict, rendered output, theme dicts). Full suite 183 green (was 174).

## Prose convention

No em dashes or en dashes in authored prose (repo/AGENTS.md convention); use periods, commas,
colons, or parentheses.

## Workflow history
- 2026-07-27 authored retroactively (its_direct/pt3-claude-opus-4.8-1m-us) to document
  already-implemented, already-verified work as an executed IPD at the human's request.

## Motivation and audience

- User need: a header background of `blue` rendered too bright/saturated on the user's terminal.
  The named palette only offers `blue` and `bright_blue`, with no way to select a muted or
  specific shade. Getting a precise color required poking the private `_header_style` dict with a
  raw ANSI code, which is not a supported API.
- Power user / CLI user: wants to pick any of the 256 xterm colors or a truecolor value from the
  Python API and the CLI, without vistab hardcoding a small named palette.
- Design goal: one resolver, used everywhere a color name was previously resolved, so the new
  formats are uniformly available and named colors keep working unchanged.

## Current behavior (verified in `src/vistab.py` before the change)

- Colors were always resolved through two class dicts, `COLORS` (fg) and `BG_COLORS` (bg), each
  mapping a NAME to the numeric part of an SGR sequence (e.g. `"blue" -> "34"`, bg `"44"`).
- The final escape is built by interpolating whatever string is stored: `f"\033[{val}m"`
  (`src/vistab.py` `_get_cell_ansi` / `_get_border_ansi`). So a stored value like `"48;5;110"`
  or `"38;2;0;0;0"` already renders correctly; the only barrier was the name-membership check.
- Resolution sites that rejected non-name values:
  1. `_compile_style_dict` (fg/bg lookups) - feeds ALL `set_*_style` methods and theme dicts.
  2. Abnormal-state styling (`self.COLORS.get(fg)` / `self.BG_COLORS.get(bg)`).
  3. CLI arg validation (`val not in Vistab.COLORS` / `... BG_COLORS`).
  4. Theme export reverse-mapping (`save-theme` / `show-code`), which mapped codes back to names.

## Implemented change

1. **New resolver `Vistab.resolve_color(value, is_bg=False)`** (`src/vistab.py:1302`), a
   `@staticmethod` returning the SGR numeric string or `None`. Accepted forms (named first so a
   name like `black` never collides):
   - Named: `"blue"` (looked up in `COLORS`/`BG_COLORS`; unchanged).
   - xterm-256 index: int `110`, numeric string `"110"`, or explicit `"256:110"` / `"color110"`
     -> `38;5;N` (fg) / `48;5;N` (bg). Out-of-range (`>255`, `<0`) returns `None`.
   - Hex: `"#aabbcc"` or 3-digit `"#abc"` (each nibble doubled) -> `38;2;r;g;b` / `48;2;r;g;b`.
   - rgb: `"rgb(r,g,b)"` or bare `"r,g,b"`; each component validated `0..255` -> truecolor.
   - Empty/None/unrecognized -> `None` (silently dropped, same contract as before).
2. **`_compile_style_dict`** (`src/vistab.py:1384`) now calls `resolve_color` for fg and bg.
   Because every `set_header_style`/`set_border_style`/`set_row_style`/`set_col_style`/
   `set_cell_style`/`set_alternating_row_style`/`set_alternating_col_style` and `set_theme`
   funnels through this one helper, they ALL gain the new formats with a single edit.
3. **Abnormal-state styling** (`src/vistab.py:1679`) resolves through `resolve_color` instead of
   the raw `.get()` name lookups.
4. **CLI validation** (`src/vistab.py:4149`, `:4155`) validates each `--*-color` / `--*-bg-color`
   flag by `resolve_color(...) is None` instead of dict membership, and the error messages now
   list the accepted formats. `none` still means "no color".
5. **Theme export** (`src/vistab.py:4468`) reverse-maps a code back to its name when possible but
   now falls back to the raw code (`rev_fg.get(d["fg"], d["fg"])`) so a 256/truecolor theme
   round-trips validly through `save-theme` / `show-code` (a raw code is re-accepted by
   `resolve_color`).

## Invariants / anti-regression

- Named colors resolve byte-identically (`"blue"->"34"`, bg `"44"`, `"bright_black"` bg `"100"`);
  pinned by `test_named_colors_unchanged`.
- Invalid/unknown inputs still return `None` and are silently dropped (same as the old membership
  check), so no style is emitted for a bad value; pinned by `test_invalid_inputs`.
- The escape-emit path is unchanged; only the stored value's allowed set widened.
- The full pre-existing suite (174 tests) continues to pass unchanged.

## Verification (ACTUAL runner output)

Baseline before the change: `174 passed in 7.21s`.

After the change, full suite:

```
$ python3 -m pytest tests/ -q
........................................................................ [ 39%]
........................................................................ [ 78%]
.......................................                                  [100%]
183 passed in 7.40s
```

New `TestColorResolution` (9 tests) covers: named unchanged, 256 index forms
(`"110"`/`110`/`"256:75"`/`"color75"`), 256 out-of-range invalid, hex (`#000000`, `#aabbcc`,
3-digit `#abc`), rgb (`rgb(...)`, bare `r,g,b`), invalid inputs, `_compile_style_dict` routing,
rendered header output contains `\033[48;5;110m` and `\033[38;2;0;0;0m`, and a theme dict with
256/truecolor emits the expected codes.

CLI end-to-end (verified manually):

```
$ printf "a,b\n1,2\n" | python3 -m vistab --header-bg-color 110 --header-color '#000000'
# header cells emit \033[38;2;0;0;0m\033[48;5;110m ...
$ printf "a,b\n1,2\n" | python3 -m vistab --header-bg-color notacolor
[ERROR] Background color 'notacolor' is not a valid background color. Use a named color,
a 256-color index (e.g. '110' or '256:110'), hex ('#aabbcc'), or 'rgb(r,g,b)'. ...
```

Note: the environment had a NON-editable copy of vistab installed
(`site-packages/vistab.py`); `pip install -e .` was run so tests exercise `src/vistab.py`.

## Non-goals

- No color-name expansion of the `COLORS`/`BG_COLORS` dicts (the resolver supersedes the need).
- No terminal-capability detection or downgrade of truecolor to 256 on limited terminals.
- No changes to the escape-emit format or to any theme's default colors.

## Detailed Implementation Checklist (TODO)

- [x] Add `Vistab.resolve_color(value, is_bg)` supporting named + 256-index + hex + rgb, with
  out-of-range and malformed inputs returning `None` (`src/vistab.py:1302`). VERIFIED by
  `test_named_colors_unchanged`, `test_256_index_forms`, `test_256_out_of_range_invalid`,
  `test_hex_truecolor`, `test_rgb_truecolor`, `test_invalid_inputs`.
- [x] Route `_compile_style_dict` fg/bg through the resolver (`src/vistab.py:1384`). VERIFIED by
  `test_compile_style_dict_uses_resolver` and `test_header_style_renders_256_in_output`.
- [x] Route abnormal-state color resolution through the resolver (`src/vistab.py:1679`). VERIFIED
  by the full suite remaining green (existing abnormal-state tests unaffected).
- [x] Update CLI color-arg validation to accept the new formats with improved errors
  (`src/vistab.py:4149`, `:4155`). VERIFIED by the manual CLI runs above (valid 256/hex accepted;
  invalid rejected with the new message).
- [x] Fix theme-export reverse mapping to fall back to raw codes (`src/vistab.py:4468`). VERIFIED
  by inspection plus `resolve_color` round-trip of raw codes covered in the resolver tests.
- [x] Add `TestColorResolution` (9 tests) to `tests/test_vistab.py:1147`. VERIFIED present.
- [x] Run the full suite and paste ACTUAL output. VERIFIED: `183 passed in 7.40s` (above).
- [x] Update the demo `tmp/demo_none_alt_rows.py` to use the supported API
  (`"fg": "#000000", "bg": "110"`) instead of poking `_header_style`. VERIFIED: output matches
  the prior private-attribute version.

## Approval and execution gate

RETROACTIVE record: this IPD documents work already implemented AND verified before it was
written, at the human's explicit request. It is filed directly in `executed/` because every
checklist item is checked and independently verified (full-suite output pasted above). No future
execution is pending.

Execution contract (restated for the record):
- Scope fence: this work changed ONLY `src/vistab.py` (color resolution) and
  `tests/test_vistab.py` (new tests), plus the disposable `tmp/` demo. It did NOT change the
  escape-emit format, default theme colors, or any non-color behavior.
- Honesty rule: the verification section pastes the ACTUAL `pytest` output; no unrun success is
  claimed.
- Commit discipline: commit ONLY the files changed by this work, path-scoped
  (`git commit -- <paths>`), never `git add -A`/`-a`, never push. (The `tmp/` demo is disposable
  and need not be committed.)
- Lifecycle: this IPD is filed in `.agents/plans/executed/` with `Status: executed`; a Workflow
  history line records the retroactive authoring.

Deviation note: an IPD would normally precede implementation. It did not here; this document is
the corrective record so the change is traceable. Future color-system work should author its IPD
first.
