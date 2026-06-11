# Research: sources/llvm-project/llvm/utils/lit/tests/malformed-test-times.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/malformed-test-times.py`
Regression that copies malformed timing data into `.lit_test_times.txt`, runs lit without ordering overrides, and checks for a fatal diagnostic instructing the user to remove the file. Integration role is discovery-time robustness against corrupt timing caches.
