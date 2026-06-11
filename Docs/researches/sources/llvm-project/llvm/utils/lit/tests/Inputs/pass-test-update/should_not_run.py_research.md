# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/pass-test-update/should_not_run.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/pass-test-update/should_not_run.py`
Single function `should_not_run(foo, bar, baz)` that always raises. It is intentionally hostile so tests can prove the updater is only called in failure/update paths where expected. No dependencies beyond Python exceptions.
