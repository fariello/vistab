---
id: 15yim-juc86
status: executed
---
<!-- aw-managed: metadata lives in .aw/records/meta/15yim-juc86.jsonl; use `aw show 15yim-juc86`; agents read .aw/AGENT_QUICKSTART.md -->
# IPD: Assess tests - close specific coverage gaps and add a coverage signal

## Concern

testing (rigor and completeness)

## Scope

the test suite (`tests/`) and CI test execution, for the library + CLI at v1.2.1.

## Goal

Confirm the tests give real confidence and close the few genuine gaps. Evidence-first result:
the suite is **strong**, 155 tests PASS (verified, both `unittest discover` and `pytest`; was
148 at first assessment, grown by the docs/self-doc/bugs/perf IPDs since), ~80%
line coverage, 319 meaningful assertions vs only 5 bare `assertIsNotNone`, deterministic (no
sleeps/random/time/order-dependence), and every 1.2.1 feature is covered. This plan proposes
narrow, high-value additions (pin an unpinned behavior, add a coverage signal), not
coverage-number chasing.

## Project conventions discovered (Step 0)

- Guiding principles: none in repo; universal fallback (honest, KISS). No em/en dashes.
- Plan lifecycle: `.agents/plans/pending/`, `YYYYMMDD-HHMM-NN-<slug>.md`.
- Stack: single-module pure-Python lib + CLI; tests use stdlib `unittest` (also `pytest`-run);
  CI runs `python -m unittest discover tests/` across Python 3.9-3.13 x ubuntu/windows.
- Test layout: `tests/test_{vistab,cli,regression,edge,streaming,config,demo}.py` + 33 golden
  fixtures in `tests/fixtures/` (byte-exact regression protection). Lens lead personas:
  testing/regression expert, QA, software engineer.

## Evidence (measured, per the lens - not self-report)

- `python -m unittest discover tests/` -> `Ran 148 tests ... OK`. `pytest -q` -> `148 passed`.
- `coverage run --source=src -m unittest discover` + `coverage report` -> **80%** (2164 stmts,
  441 missed).
- Missed-line -> function bucketing: the bulk of the uncovered 20% is CLI demo/help plumbing
  (`_demo_subject_lines` 66, `print_coordinate_styles_demo` 28, `print_themes_demo` 12, `_rev`
  24, `_apply_clr` 19, `main`/arg-handling) plus streaming branches (`_process_stream` 30,
  `stream`/`stream_exhaust` ~38) and `_ansi_safe_clip` (22).
- Feature coverage grep: bidi (2 files), set_color/--no-color (1), F/E grouped codes (1),
  colspan (3), max_width (1), showcase (1), utf-8/non-UTF-8 (4). `set_bidi(False)` and all
  `on_wrap_conflict` modes are directly tested.
- Quality: 319 assertEqual/In/Raises/etc.; no flakiness constructs found.

## What is already strong (recorded so it is not re-litigated)

- Byte-exact golden fixtures pin rendered output for demos, themes, colspan, streaming, edge
  1x1/1xN, ANSI wrap/leak, jagged handling.
- Recently-changed 1.2.1 code is pinned: bidi isolates + width-neutrality + non-RTL
  byte-identical; F/E grouping incl. F0/negative/non-numeric-fallback; colspan max_width;
  the non-UTF-8 stdio fix (`TestNonUTF8Environment`).
- Cross-version reality: the suite runs on the real CI matrix (3.9-3.13), which already caught a
  3.14-only annotation bug.

## Findings

Severity = impact if left alone; Remediation Risk = Fix-Bar gate.

| ID | Severity | Remediation Risk | Persona | Area | Finding | Evidence |
|----|----------|------------------|---------|------|---------|----------|
| T1 | Medium | Low | testing/QA | regression protection | Integer rounding at the `.5` half-boundary needs a dedicated pin. bugs-assess B1 is now EXECUTED: `_fmt_int`/`_fmt_comma_int` round half AWAY from zero via `decimal.ROUND_HALF_UP` (helper `_round_half_up`), so `i(2.5)=3`, `i(-2.5)=-3`, `i(0.5)=1`. The suite has no test asserting this specific half-boundary behavior across {0.5,1.5,2.5,3.5,-0.5,-1.5}; a future refactor could silently regress it. Pin the CURRENT (post-B1) behavior. | tests/test_vistab.py rounding tests; behavior at src/vistab.py `_fmt_int`/`_fmt_comma_int` + `_round_half_up` helper |
| T2 | Medium | Low | testing/software-eng | CI execution / measurement | Coverage is not measured or reported anywhere; the 80% figure is only known from an ad-hoc run. There is no signal to notice a coverage cliff when code is added (e.g. a new CLI path shipping untested). | no `coverage`/`--cov` in `.github/workflows/*.yml` or `pyproject.toml` |
| T3 | Low | Low | testing/QA | edge coverage | `_ansi_safe_clip` (22 missed lines) is exercised indirectly but has no direct test for clipping a cell that mixes wide CJK + ANSI at a boundary (the hard case: not splitting a 2-wide glyph or an escape sequence). | coverage: `_ansi_safe_clip` 22 missed; no direct CJK+ANSI clip test |
| T4 | Low | Low | testing | streaming branches | The stream + `max_cols` truncation branch and some `_process_stream` error/EOF branches (~30 lines) are uncovered; streaming is a distinct code path from `draw()`. | coverage: `_process_stream` 30, `stream` branches; src/vistab.py:2344-2364 |

| T5 | Medium | Low | testing/QA | edge coverage (degenerate shapes) | Minimal/degenerate table shapes are only partially and indirectly covered. Existing: 1x1 via CLI with a two-WORD value with/without header (`test_regression.py:302-310`, and the two fixtures render identically); 1xN single-row header-only byte-exact (`test_vistab.py:313-322`); colspan-across-two WITH a header. NOT covered at the API level: single cell with an EMPTY value or a single-WORD value (with/without header); a single row of two cells with empty/word permutations and NO header; a colspan across two cells with NO header; a single COLUMN with two data rows (no coverage at all); whitespace-only cell; None-in-both-cells parity with `''`; multi-line content in a 1x1. The completely-empty `Vistab().draw()` (data `[]`) return value is handled by the separate bug IPD `20260719-drawemptystr-01` (returns `""`); Step 5d pins the corrected value and the `[]`-vs-`['']` distinction. These degenerate shapes are classic off-by-one / boundary-glyph bug nests. | subagent survey of tests/; `test_regression.py:302-320`, `test_vistab.py:313-322`, `_cell` helper `test_vistab.py:904-908` |

No Blocker/High. No flaky/brittle/low-value tests found to remove (a common testing-lens
finding); the suite is lean and meaningful.

### Note from probing T5 (RESOLVED and EXECUTED via a separate bug IPD)

A live probe of the degenerate shapes found that `Vistab().draw()` on a completely empty table
(no header, no rows, data `[]`) returned **`None`**, not a string, breaking naive callers
(`print`, `.splitlines()`, concatenation). That was a latent BUG. It was filed, plan-reviewed, and
EXECUTED as a separate bug IPD: `.agents/plans/executed/20260719-1916-01-empty-table-draw-returns-
none.md` (finding E1, commit `389aca2`); `draw()` now returns `""` (matching the documented
`-> str` contract and `stream()` -> `[]`), with `tests/test_vistab.py::TestEmptyTableDraw` already
pinning `Vistab().draw() == ""` AND the `['']`/`[None]`-still-draws-a-box distinction. Therefore
Step 5 must NOT re-add those assertions; it references `TestEmptyTableDraw` and covers only the
remaining degenerate shapes. Confirmed-good
degenerate renders from the probe (safe to pin as-is): 1x1 header+empty, 1x1 no-header word,
`['']`/`[None]` one-cell box, 1-col 2-row, colspan-across-two no-header, and multi-line 1x1.
Key distinction locked by both plans: truly-empty `[]` -> `""`; a present one-empty-cell
structure (`['']`, `[None]`, `set_header([''])`) -> a drawn one-cell box.

## Proposed changes (ordered, validatable)

| Step | Source finding IDs | Change | Files | Remediation Risk | Validation |
|------|--------------------|--------|-------|------------------|------------|
| 1 | T1 | Add a characterization test pinning integer rounding at `.5` boundaries for `i` and `I` across {0.5,1.5,2.5,3.5,-0.5,-1.5,-2.5}, asserting the CURRENT post-B1 round-half-AWAY-from-zero behavior: `0.5->1`, `1.5->2`, `2.5->3`, `3.5->4`, `-0.5->-1`, `-1.5->-2`, `-2.5->-3`. Any future change to `_round_half_up`/`_fmt_int`/`_fmt_comma_int` must update this test in the same change (deliberate + visible). | tests/test_vistab.py | Low | Test encodes the current outputs; fails if rounding changes without an accompanying test update. Verify each expected value against a live run before committing (do not hand-wave the numbers). |
| 2 | T2 | Add a coverage signal: (i) declare `coverage` in `pyproject.toml`'s `[dev]`/optional-dependencies (CI installs `.[dev]`, so an undeclared `coverage` would make the CI step fail - plan-review verified `coverage` 7.15.0 works locally and reproduces 80%, but it is NOT currently a declared dep); (ii) a documented `coverage run --source=src -m unittest discover tests/ && coverage report` recipe in CONTRIBUTING's testing section; (iii) a NON-GATING coverage step, added as its OWN job with `continue-on-error: true`, mirroring the existing `benchmark` job in `.github/workflows/test.yml` (added by the executed performance IPD) - do NOT hard-fail on a threshold initially. | pyproject.toml, CONTRIBUTING.md, `.github/workflows/test.yml` (new `coverage` job) | Low | `coverage report` reproduces ~80% locally; CI prints a coverage number in a non-gating job; the recipe runs from a clean `.[dev]` install. |
| 3 | T3 | Add a clip test that exercises `_ansi_safe_clip` through the PUBLIC path (do not call the private method directly): set `on_wrap_conflict = "clip"` and a narrow `max_width`, put a cell mixing CJK (2-wide) + ANSI color in it, `draw()`, and assert the max visible (ANSI-stripped) line width is exactly the limit, no half 2-wide glyph, and no dangling/severed escape sequence. Plan-review verified this path reaches `_ansi_safe_clip` at src/vistab.py:3194-3195 (and the overflow-warn variant at :3191-3192) and clips CJK+ANSI correctly to the boundary. | tests/test_edge.py or test_vistab.py | Low | New test passes; visible width == limit; ANSI balanced; no half-glyph. |
| 4 | T4 | Add streaming branch tests: (a) `stream` with `set_max_cols` narrower than the data (truncation-during-stream), and (b) an empty stream / EOF-before-sample-fills case, asserting no crash and correct output. | tests/test_streaming.py | Low | New tests pass; cover the currently-missed stream/max_cols and EOF branches. |
| 5 | T5 | Add byte-exact API-level tests for degenerate minimal-table shapes (new `TestDegenerateShapes` class in tests/test_vistab.py, using `Vistab()` + `set_header`/`add_row`/`ColSpan`/`draw().splitlines()`, comparing to literal box-drawing lines like `test_colspan_junction_header_only_table`). All columns are auto-dtype (so per bugs-B3, `None` renders identically to `""`; the None variants below assert byte-equality with the `""` variant rather than duplicating expected blocks). Shape/terminology fixed explicitly: a single list is ONE ROW of cells (`['']` = 1x1; `['','']` = 1 row x 2 cells); a list of lists is ROWS (`[['']]` = 1x1; `[[''],['']]` = 2 rows x 1 col). WORD_PERMS below = the 4-way set {empty-empty, word-empty, empty-word, word-word} (both asymmetric orderings, where uneven-column-width bugs hide). Cases: (5a) single cell 1x1 - {empty `''`, single word} x {with header, no header} = 4; plus the `[None]`/`[[None]]` 1x1 variants asserting the same box as `''`. (5b) single row of TWO cells (`['a','b']`) - WORD_PERMS x {with header, no header} = 8; each with a `[None,...]` variant asserting byte-equality to its `''` counterpart; plus a colspan-across-two with NO header (with-header colspan already pinned). (5c) single COLUMN, TWO rows (`[['a'],['b']]`) - WORD_PERMS (top/bottom cell) x {with header, no header} = 8; each with a `[[None],[None]]`-style variant asserting byte-equality to its `''` counterpart. (5d) other degenerate: whitespace-only single cell (`'   '`), multi-line cell `'a\nb'` in a 1x1. NOTE: the completely-empty `Vistab().draw() == ""` case and the `['']`/`[None]`-still-draws-a-box distinction were ALREADY implemented when the bug IPD `20260719-drawemptystr-01` was executed (commit `389aca2`, `tests/test_vistab.py::TestEmptyTableDraw`); Step 5 MUST NOT duplicate them - reference that class instead. Do NOT duplicate the existing CLI 1x1/1xN regression tests or the header-only byte-exact test. | tests/test_vistab.py | Low | New tests pass; each `""`-case expected block generated FROM a live `draw()` run and eyeballed for correct degenerate geometry (corners, tees, no dangling dividers); each `None` case asserted byte-equal to its `""` counterpart; the `[]`->`""` vs `['']`->box distinction pinned. |

## Deferred / out of scope (with reason)

None deferred. All four are Low Remediation Risk (test/CI additions). The large CLI-demo/help
uncovered region is intentionally NOT chased (see scope check).

## Scope check

- Over-scope: do NOT chase 100% by testing every CLI demo/help print path (`_demo_subject_lines`,
  `print_*_demo`); those are low-risk presentation code and byte-exact fixtures already cover the
  main demos. Adding line-coverage tests there is coverage-number chasing (Complexity axis).
- Under-scope: the unpinned rounding behavior (T1) and the absent coverage signal (T2) are the
  real gaps; proposed.

## Required tests / validation

- After steps 1,3,4,5: `python -m unittest discover tests/` and `pytest -q` green; new tests fail
  if the pinned behavior regresses. Baseline is 155 tests before this IPD; expect it to grow.
- Step 5: every expected byte-exact block MUST be generated from a live `draw()` run (not
  hand-written) and visually checked for correct degenerate geometry before pinning; paste the
  actual runner output when reporting the run.
- Step 2: `coverage report` reproducible locally and printed in CI (non-gating).
- No em/en dashes; fixtures unchanged (these are additive tests, not output changes).

## Spec / documentation sync

None (tests + CI + a CONTRIBUTING recipe only; no product behavior change). If T2 adds a
documented coverage command, note it in CONTRIBUTING's testing section.

## Open questions

- T2 coverage posture: RESOLVED (human, 2026-07-19 plan-review) -> **non-gating print only**. The
  coverage job runs with `continue-on-error: true` and prints the percentage; it NEVER fails the
  build (no threshold gate, no floor comment). Revisit only if coverage drifts down over time.
- T1/B1 sequencing is RESOLVED: bugs-assess B1 is already executed (rounding is now half-away-
  from-zero). T1 therefore pins the settled post-B1 behavior; no coordination pending.

## Approval and execution gate

This IPD is a proposal. It MUST be reviewed and approved by a human before execution; it is NOT
auto-executed.

1. Review (optionally `/plan-review`, which sets `Status: reviewed`). Update `Status:` with a
   Workflow-history line at each step.
2. On approval, set `Status: approved` (+ `Approval:` line), add the tests + coverage signal,
   run the suite, confirm green.
3. Then set the terminal `Status:` and `git mv` this IPD from `.agents/plans/pending/` to
   `.agents/plans/executed/`.

Execution contract (added by plan-review 2026-07-19):
- Scope fence: this plan ADDS tests (T1, T3, T4, T5) plus a coverage signal (T2 = a `[dev]` dep
  declaration, a CONTRIBUTING recipe, and a non-gating CI coverage job). It changes NO product
  behavior and NO existing test outputs; existing golden fixtures stay byte-identical. No
  refactors of `src/vistab.py`.
- Honesty: paste the ACTUAL runner output (`python -m unittest discover tests/` and `pytest -q`)
  when reporting; never claim an unrun pass. For T1 and T5, every pinned/expected value MUST be
  generated from a live run, not hand-written.
- Do not duplicate `tests/test_vistab.py::TestEmptyTableDraw` (already covers the empty-table and
  `[]`-vs-`['']` cases from executed IPD `20260719-drawemptystr-01`).
- Commit path-scoped (`git commit -- <paths>`), never `git add -A`, never push.
- Resolved decisions (no longer blocking): T1/B1 sequencing resolved (B1 executed; T1 pins the
  settled round-half-away-from-zero behavior); the empty-table return is resolved and executed
  (`""`). Remaining open question for approval: T2 coverage gating posture (see Open questions).
