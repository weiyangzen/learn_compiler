# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/max-time/slow.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/max-time/slow.py`
Tiny helper that just sleeps for 60 seconds. Its only purpose is to create a long-running test in a portable way, especially for Windows-like environments lacking `/bin/sleep`. Integration role is overall suite timeout behavior.
