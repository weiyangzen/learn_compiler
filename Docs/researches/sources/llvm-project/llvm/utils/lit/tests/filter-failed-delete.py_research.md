# Research: sources/llvm-project/llvm/utils/lit/tests/filter-failed-delete.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/filter-failed-delete.py`
Tests `--filter-failed` behavior when a previously failing test file has been deleted. It clones a fixture tree, runs lit once to record failures, removes `fail.txt`, reruns with `--filter-failed`, and checks selection counts. Integration role is stale-failure-record handling.
