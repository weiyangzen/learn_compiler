# Research: sources/llvm-project/llvm/test/tools/llvm-remarkutil/Inputs/instruction-count-with-dbg-loc.yaml

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-remarkutil/Inputs/instruction-count-with-dbg-loc.yaml`
Purpose: Instruction-count remark fixture with debug locations.

Important symbols/configuration: Three `asm-printer` `InstructionCount` remarks, each with `NumInstructions` and `DebugLoc`.

Dependencies: LLVM remark YAML schema.

Integration role: Tests counting/reporting of instruction-count remarks with source-location support.

Risks: Uses document terminator `...` after each remark; parsers must handle multi-document YAML cleanly.

Study notes: The numeric payload is in `Args[0].NumInstructions`.
