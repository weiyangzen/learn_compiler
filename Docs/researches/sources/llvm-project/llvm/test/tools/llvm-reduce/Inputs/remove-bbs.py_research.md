# Research: sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/remove-bbs.py

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/remove-bbs.py`
Purpose: Counts “interesting” basic blocks/uses after stripping line comments.

Important symbols/configuration: Removes text after `;`, counts lines starting with `interesting` or containing `%interesting`, requires exactly `6`.

Dependencies: Python `sys`.

Integration role: Interestingness oracle for basic-block deletion tests.

Risks: `startswith("interesting")` is whitespace-sensitive; indented labels would not match. `%interesting` in non-BB contexts also increments the count.

Study notes: Comment stripping is the only syntax awareness.
