# Research: sources/llvm-project/llvm/test/tools/llvm-remarkutil/filter/Inputs/filter.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-remarkutil/filter/Inputs/filter.yaml`
Purpose: Baseline ordered remark stream for filter tests.

Important symbols/configuration: Three remarks: `!Passed pass1`, `!Missed pass2`, `!Analysis pass3`; `pass3` includes an arg-level `DebugLoc`.

Dependencies: LLVM remark YAML schema.

Integration role: Tests filtering by pass/type/function and preservation of nested debug-location metadata.

Risks: Nested `DebugLoc` under an arg is easy for simplistic serializers to drop.

Study notes: This file covers both top-level and arg-level location fields.
