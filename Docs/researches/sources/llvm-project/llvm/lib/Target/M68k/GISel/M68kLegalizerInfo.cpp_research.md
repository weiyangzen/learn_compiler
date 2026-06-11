# Research: sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kLegalizerInfo.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kLegalizerInfo.cpp`
- Purpose: defines GlobalISel legalization actions for a small M68k type/op set.
- Important symbols/configuration: legalization for `G_ADD/G_SUB/G_MUL/G_UDIV/G_AND`, `G_CONSTANT`, `G_FRAME_INDEX/G_GLOBAL_VALUE`, `G_STORE/G_LOAD`, `G_PTR_ADD`.
- Dependencies: `LegalizerInfo`, `LLT`, target opcode enums.
- Integration role: constrains M68k GISel to 8/16/32-bit scalars and 32-bit pointers with specific memory descriptors.
- Risks: very small legalization surface; many generic ops/types are unsupported and will require expansion elsewhere or fail.
