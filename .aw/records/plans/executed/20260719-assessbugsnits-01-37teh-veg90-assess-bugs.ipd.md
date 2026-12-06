---
id: 37teh-veg90
status: executed
---
<!-- aw-managed: metadata lives in .aw/records/meta/37teh-veg90.jsonl; use `aw show 37teh-veg90`; agents read .aw/AGENT_QUICKSTART.md -->
# IPD: Assess bugs - minor correctness nits (engine is robust)

## Concern

bugs / correctness

## Scope

whole library + CLI (`src/vistab.py`), v1.2.1. Focus on defects in existing behavior
(wrong output / reachable-path failures), verified by reproduction, not inference.

## Goal

Find and fix outright incorrectness. Result: the render/format engine is **robust**. Across 11
targeted reproductions (rounding, encoding/CJK, None handling, wrap-conflict modes, colspan
validation, the `max_width` invariant, streaming late-row behavior, strict-combine data
integrity) there were NO crashes, NO data-loss paths, and NO correctness failures on reachable
paths. Three minor, low-risk nits remain, proposed below.

## Project conventions discovered (Step 0)

- Guiding principles: none in repo; universal fallback (honest behavior, KISS). No em/en dashes.
- Plan lifecycle: `.agents/plans/pending/`, `YYYYMMDD-HHMM-NN-<slug>.md`.
- Stack: single-module pure-Python lib + CLI; dep wcwidth; no DB/network/threads (a race/TOCTOU
  surface is essentially absent).
- Lens lead personas: QA engineer, software engineer, data-integrity view.

## What was verified correct (NOT changed; recorded so it is not re-litigated)

- `max_width` is never exceeded across plain / colspan / unbreakable-token / CJK stress cases,
  and every rendered line is width-uniform.
- CJK 2-wide chars align correctly at narrow `max_width` (11-15) with no off-by-one.
- All `on_wrap_conflict` modes (warn/clip/overflow/error) behave as intended.
- `set_cell_span` validation raises clear, specific errors for span-past-end / col- / row-
  out-of-range; `combine=None` strict mode blocks silent overwrite of a non-empty covered cell.
- Streaming holds fixed geometry from the sample (a late wide row is fit to it, not misaligned) -
  the documented tradeoff, not a bug.
- No bare `except:`, no mutable default arguments, no obvious swapped-arg/off-by-one in the
  width/wrap core.

## Findings

Severity = impact if left alone; Remediation Risk = Fix-Bar gate.

| ID | Severity | Remediation Risk | Persona | Area | Finding | Evidence |
|----|----------|------------------|---------|------|---------|----------|
| B1 | Medium | Low | QA | integration-correctness / surprising output | Integer formatting uses Python `round()`, which is round-half-to-EVEN (banker's). So `i`/`I` render `0.5 -> 0`, `2.5 -> 2`, `3.5 -> 4`. A user expecting round-half-up gets a silently "wrong-looking" integer, and the behavior is undocumented. Reachable via any `.5` value in an int column. | src/vistab.py:2506 (`str(int(round(...)))`), :2514 (`f"{int(round(...)):,d}"`); reproduced: i(2.5)=2, i(0.5)=0 |
| B2 | Low | Low | engineer | swallowed error | A malformed/invalid `~/.config/vistab/themes.json` is swallowed by `except Exception: pass`, so custom themes silently fail to load with no warning; the user cannot tell their config is broken. | src/vistab.py:3762-3766 |
| B3 | Low | Low | QA | contract / None handling | A `None` cell in ANY numeric code column renders the literal string `"None"` rather than a blank or a clear signal. It does not crash (FallbackToText), but `"None"` in a number column is misleading output. Plan-review verified this affects ALL numeric-ish codes: `i`, `I`, `f`, `F`, `e`, `E`, and `a` (auto), not just `i`/`f`/`a`. | reproduced (plan-review): `i/I/f/F/e/E/a <- None` all -> `"None"`; FallbackToText path in `_str`/`_fmt_*` |

No Blocker/High findings. No data-loss, corruption, auth, or crash-on-reachable-path defects.

## Proposed changes (ordered, validatable)

| Step | Source finding IDs | Change | Files | Remediation Risk | Validation |
|------|--------------------|--------|-------|------------------|------------|
| 1 | B1 | Decide and document the integer rounding policy. If round-half-up is chosen (recommended for least surprise), implement it with `decimal.Decimal(str(x)).quantize(Decimal(0), rounding=ROUND_HALF_UP)` (which is symmetric: `-2.5 -> -3`). Do NOT use `math.floor(x + 0.5)`: plan-review verified it is WRONG for negative `.5` ties (`-0.5 -> 0`, `-1.5 -> -1`, toward zero, not half-away-from-zero). Alternatively, if banker's rounding is intended, keep it and document it explicitly in API.md/docstrings. Do NOT change silently. Line refs (current): `src/vistab.py:2514` `_fmt_int`, `:2522` `_fmt_comma_int`. | src/vistab.py:2514,2522; docs/API.md | Low | New tests pin the chosen behavior for {0.5,1.5,2.5,3.5,-0.5,-1.5,-2.5} INCLUDING negatives; docstring/API updated; other fixtures unchanged (audit for any fixture exercising a `.5` value). |
| 2 | B2 | On a themes.json that exists but fails to parse, emit a one-line WARNING to stderr (path + reason) instead of silent `pass`; still continue without the custom themes. | src/vistab.py:3762-3766 | Low | A deliberately-corrupt themes.json produces a stderr warning naming the file; a valid one still loads silently; startup never crashes. |
| 3 | B3 | Render `None` as an empty cell (or a configurable placeholder) for ALL numeric codes (`i`, `I`, `f`, `F`, `e`, `E`, `a`), not the literal `"None"`; keep text (`t`) columns rendering `str(None)` only if explicitly text. Confirm this does not change how legitimate string "None" data renders. | src/vistab.py `_fmt_*`/`_str` None handling | Low | Test: `None` in each numeric code column -> empty (or placeholder); literal string "None" in a `t` column -> unchanged; no crash. |

## Deferred / out of scope (with reason)

None deferred. All three are Low Remediation Risk. B1 is the only one that touches rendered
numeric output, hence pinned with tests and paired with a doc decision.

## Scope check

- Over-scope: none. Did NOT propose broad defensive rewrites, a numeric-formatting overhaul, or
  concurrency guards (no threading/IO race surface exists). The engine is sound; only real nits
  are proposed.
- Under-scope: B1's rounding policy is the one genuinely user-visible correctness decision;
  proposed with an explicit choice + tests rather than left implicit.

## Required tests / validation

- New regression tests for B1 (rounding of .5 boundaries incl. negatives) pinning the chosen
  policy; B2 (corrupt-config warning); B3 (None in numeric -> empty).
- Full existing suite stays green and fixtures unchanged EXCEPT any fixture that legitimately
  exercised a `.5 -> even` rounding (audit for that when B1 lands; if one exists it documents
  the change).
- `python -m pytest` / `unittest discover` green; no em/en dashes.

## Spec / documentation sync

- B1 changes (or documents) user-visible numeric output -> update API.md `set_cols_dtype` /
  `set_precision` and add a CHANGELOG entry (Fixed or Changed depending on the decision).
- B2/B3 are behavior refinements -> CHANGELOG note; API.md if the None-rendering contract is
  stated anywhere.

## Open questions

- B1 rounding policy: RESOLVED (human, 2026-07-19 plan-review) -> **round half-up**. Integer
  codes (`i`/`I`) will use symmetric round-half-away-from-zero (`2.5 -> 3`, `-2.5 -> -3`) via
  `decimal.Decimal(str(x)).quantize(Decimal(0), rounding=ROUND_HALF_UP)`. This is a user-visible
  behavior change to `.5` output; it ships in the next version (CHANGELOG `[Unreleased]` Fixed,
  since it corrects surprising undocumented behavior) and its tests must cover negatives.
- B3 None rendering: RESOLVED (human, 2026-07-19 plan-review) -> **empty cell**. `None` in a
  numeric-code column renders as an empty string; no configurable placeholder / new API is added
  (avoids scope creep). A literal string `"None"` in a `t` (text) column is unaffected.

- Cross-plan (added by plan-review 2026-07-19): the tests IPD
  (`.agents/plans/pending/20260719-1530-01-assess-tests.md`, finding T1) will add a
  characterization test pinning integer `.5`-boundary rounding. B1 here CHANGES that behavior (if
  round-half-up is chosen). Sequence so B1 lands first (or together): the T1 pinning test must be
  written to B1's CHOSEN behavior, never pin banker's rounding and then break it. If B1 is
  approved, execute B1's own rounding tests and T1's pin as one consistent change.

## Approval and execution gate

This IPD is a proposal. It MUST be reviewed and approved by a human before execution; it is NOT
auto-executed.

1. Review (optionally `/plan-review`, which sets `Status: reviewed`); resolve the B1 rounding
   decision. Update `Status:` with a Workflow-history line at each step.
2. On approval, set `Status: approved` (+ `Approval:` line), implement, add regression tests,
   sync API.md/CHANGELOG for behavior-affecting items (B1, possibly B3).
3. Then set the terminal `Status:` and `git mv` this IPD from `.agents/plans/pending/` to
   `.agents/plans/executed/`.

Execution contract (added by plan-review 2026-07-19):
- Scope fence: this plan touches ONLY `_fmt_int`/`_fmt_comma_int` rounding (B1), the themes.json
  load site (B2), and the `_str`/`_fmt_*` None handling (B3), plus their tests + docs. No
  unrelated refactors, no numeric-formatting overhaul, no concurrency work.
- Honesty: when reporting the suite result, paste the ACTUAL runner output
  (`python -m unittest discover tests/`); never claim an unrun pass.
- Commit path-scoped (`git commit -- <paths>`), never `git add -A`, never push.
- Decisions resolved at plan-review (no longer blocking): B1 = round half-up (symmetric,
  ROUND_HALF_UP); B3 = render None as an empty cell. All three items (B1, B2, B3) are approved to
  execute; B1 coordinates with the tests IPD's T1 pin (see cross-plan note).
