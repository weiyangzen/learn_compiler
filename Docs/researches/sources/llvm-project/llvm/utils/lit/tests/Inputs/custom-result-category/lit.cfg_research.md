# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/custom-result-category/lit.cfg

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/custom-result-category/lit.cfg`
Suite config for the custom result-category test. It imports local `format.py` via `site.addsitedir`, then installs `format.MyFormat()` as the test format. Risk/study note: visible code references `os.path.dirname(__file__)` without importing `os`, so the fixture relies on broader context or is intentionally broken for a test.
