# Research: sources/llvm-project/llvm/utils/lit/tests/filter-failed.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/filter-failed.py`
Baseline `--filter-failed` test. It seeds new pass/fail files after an initial run and checks that only previously failing/unresolved/xpass tests are rerun, with proper “Excluded” accounting in the summary. Integration role is selection logic for persisted failure state.
