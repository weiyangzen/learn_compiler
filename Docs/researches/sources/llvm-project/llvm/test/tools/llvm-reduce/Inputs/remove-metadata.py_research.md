# Research: sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/remove-metadata.py

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/remove-metadata.py`
Purpose: Simple predicate: interesting if any line contains `!interesting`.

Important symbols/configuration: Immediate `sys.exit(0)` on first match.

Dependencies: Python `sys`.

Integration role: Used for metadata stripping/reduction tests.

Risks: No parsing; comments or strings containing `!interesting` count.

Study notes: This is the minimal interestingness helper in the set.
