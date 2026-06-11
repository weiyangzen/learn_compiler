# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update-retry/multiple-split-file-enough-retries.in

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/diff-test-update-retry/multiple-split-file-enough-retries.in`
Integrated test with `ALLOW_RETRIES: 5`, `split-file`, copied `out.txt`, and four `diff --strip-trailing-cr` checks against split expected fragments. It exercises test-updater plus retry flow where enough retries exist to update successive expected chunks.
