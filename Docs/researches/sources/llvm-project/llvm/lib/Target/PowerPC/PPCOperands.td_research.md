# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCOperands.td

Source group: `group-006555-23b6f09740f9`
Grouped report: `Docs/researches/groups/group-006555-23b6f09740f9_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCOperands.td`
- Purpose: TableGen definitions for PowerPC operand classes, especially immediates, relocatable immediates, branch targets, CR masks, displacement forms, TLS operands, and parser/encoder/decoder bindings.
- Important symbols/config:
  - Reusable operand base classes: `ImmediateAsmOperand`, `ImmediateOp`, `UImmediateOp`, `ImmediateRelocOp`, `UImmediateRelocOp`.
  - Multiclasses generate full operand families plus DAG pattern leaves: `SignedImmediate`, `UnsignedImmediate`, `SignedImmediateReloc`, `SignedImmediateWithPCRel`, etc.
  - Immediate transform: `NEG_S32`.
  - Concrete operand families: `u1imm`..`u32imm`, `s5imm`, `s16imm`, `s17imm`, `s32imm`, `s34imm`, 64-bit variants, `neg_s32imm`, `immZero`, `atimm`.
  - Addressing/displacement operands: `dispRI`, `dispRIX`, `dispRIX16`, `dispRI34`, `dispRI34_pcrel`, SPE forms, TLS/call forms.
- Dependencies:
  - Binds to parser predicate methods, print/decoder/encoder methods implemented elsewhere in the PPC backend.
  - Uses fixup names like `PPC::fixup_ppc_half16`, `fixup_ppc_pcrel32`, `fixup_ppc_imm34`.
- Integration role: foundational operand schema for instruction definitions, asm parsing/printing, MC encoding, and SelectionDAG immediate matching.
- Risks:
  - Many “special case” operands intentionally diverge between parse/print width and semantic width (`s17imm`, `u8imm_trunc`, `immZero`), so misuse in instruction defs could cause encoding/assembly mismatches.
  - PC-relative vs non-PC-relative variants are split at operand-definition level, so instruction defs must pick the correct one.
- Study notes:
  - `s17imm` exists mainly for GNU assembler compatibility on `addis/lis`.
  - `immZero` is explicitly assembly/MC-only and not meant for DAG pattern matching.
  - Comments clearly separate operand schema from actual instruction semantics, useful when tracing backend encoding bugs.
