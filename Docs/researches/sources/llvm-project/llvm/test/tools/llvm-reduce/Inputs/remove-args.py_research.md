# Research: sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/remove-args.py

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/remove-args.py`
Purpose: Marks IR interesting only if both an `%interesting` argument token and a call to `@interesting` remain.

Important symbols/configuration: Two booleans, `InterestingArgumentPresent` and `FunctionCallPresent`; success requires both.

Dependencies: Plain text scan via Python `sys`.

Integration role: Used to test argument removal passes without losing the target callsite relationship.

Risks: String matching is naive; comments and unrelated identifiers can satisfy conditions.

Study notes: This fixture is checking co-occurrence, not SSA correctness.
