# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/allow-retries/succeeds-within-limit.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/allow-retries/succeeds-within-limit.py`
Stateful retry test: script uses a counter file and exits successfully only on the fourth invocation while the directive allows five retries. Integration role: validates `_runShTest()` retry loop and flaky/fixed result categorization.
