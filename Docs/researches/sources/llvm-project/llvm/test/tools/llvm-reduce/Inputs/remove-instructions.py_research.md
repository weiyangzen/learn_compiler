# Research: sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/remove-instructions.py

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/remove-instructions.py`
Purpose: Counts `%interesting` occurrences and requires exactly five to remain.

Important symbols/configuration: Strips comments, increments `InterestingInstructions` on `%interesting`, prints the running count on every line, exits `0` only at count `5`.

Dependencies: Python `sys`.

Integration role: Interestingness script for instruction removal tests.

Risks: Per-line debug printing is noisy and may matter if callers consume stdout. Naive substring matching can overcount.

Study notes: The printed counter suggests tests may also check reducer interaction with stdout chatter.
