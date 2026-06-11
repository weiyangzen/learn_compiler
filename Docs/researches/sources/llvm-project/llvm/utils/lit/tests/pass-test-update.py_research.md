# Research: sources/llvm-project/llvm/utils/lit/tests/pass-test-update.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/pass-test-update.py`
Regression for `--update-tests --ignore-fail` with a test updater that should only run on failure-like cases. It checks that the updater exception is surfaced for an unresolved failing test, while pass/pass-silent/XFAIL succeed normally and XPASS is still treated as a failing condition with detailed output. Integration role is updater invocation policy and failure rendering.
