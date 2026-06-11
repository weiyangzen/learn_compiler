# Research: sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/reduce-distinct-metadata.py

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/reduce-distinct-metadata.py`
Purpose: Checks that certain `interesting_N` markers appear exact counts matching a depth map.

Important symbols/configuration: `depth_map = {"0": 1, "1": 3, "2": 3, "3": 2, "4": 1}`; for each index `0..4`, regex-matches `interesting_i` across all lines and exits `1` on count mismatch.

Dependencies: Python `re`, `sys`; assumes text input is line-oriented.

Integration role: Interestingness predicate for metadata-reduction tests, especially preserving a distinct metadata graph shape/count.

Risks: Uses `input` as a variable name, shadowing the built-in. Reads whole file eagerly. Regex is broad (`.*interesting_i.*`) and may match comments or unrelated text.

Study notes: The test is about multiplicity, not ordering.
