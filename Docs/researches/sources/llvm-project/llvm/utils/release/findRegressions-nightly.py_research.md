# Research: sources/llvm-project/llvm/utils/release/findRegressions-nightly.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/release/findRegressions-nightly.py`
- Purpose: compares two nightly test logs and reports pass/fail regressions and timing-result disappearance/new-pass events.
- Key symbols/config: `parse()` consumes `TEST-(PASS|FAIL|RESULT...)` lines; globals `test`, `exectime`, `comptime`, `tp`, and `exp` define the expected metric names; `diffResults()` performs the old-vs-new comparison.
- Dependencies / risks / study notes: legacy Python style and brittle text parsing; local variable `test = {}` shadows the global `test` list inside `parse()`; the data-population loop appears wrong (`for k in test:` then `test[fname][k] = "NA"`), suggesting malformed result structures; best read as an old ad hoc release script, not a robust parser.
