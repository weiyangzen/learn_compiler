# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrInfo.td

Source group: `group-006624-aad0781c88fd`
Grouped report: `Docs/researches/groups/group-006624-aad0781c88fd_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrInfo.td`
- Purpose: root TableGen aggregation file for X86 instruction metadata.
- Important symbols/configuration:
  - Includes are the structure here: fragments, predicates, operands, formats, utils, GISel support, then subsystem files (`Misc`, `Arithmetic`, `CMovSetCC`, `Control`, `SSE`, `AVX512`, `AVX10`, `AMX`, `RAOINT`, `System`, compiler pseudos, asm aliases).
  - This is the input that ultimately produces `X86GenInstrInfo.inc`.
- Dependencies: every included `.td` file; ordering matters because later files rely on operand classes, predicates, formats, and helper multiclasses defined earlier.
- Integration role: central assembly point for codegen, MC emission, disassembly metadata, and generated helper declarations/TSFlags.
- Risks:
  - Include ordering is semantic, not cosmetic.
  - Feature-specific files are split by subsystem, so duplicate mnemonics across legacy/VEX/EVEX/APX forms must remain globally coherent here.
- Study notes: use this file as the map of the backend’s instruction surface; for any opcode family, first locate its subsystem include here.
