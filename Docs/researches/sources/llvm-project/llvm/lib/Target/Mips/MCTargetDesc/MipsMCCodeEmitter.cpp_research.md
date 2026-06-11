# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCCodeEmitter.cpp

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCCodeEmitter.cpp`
- Converts `MCInst` to encoded bytes and produces associated fixups. This is the front end of object emission before `MipsAsmBackend` patches/serializes relocations.
- `encodeInstruction()` performs late instruction rewriting before TableGen emission: large 64-bit shifts are lowered to `*32` opcodes, compact branches are register-swapped to satisfy encoding constraints, and microMIPS opcode remapping is attempted through generated mapping helpers.
- The file contains many operand encoders for branches, jumps, memory forms, scaled immediates, register lists, MOVEP encoding, `%specifier(expr)` fixup creation, and microMIPS-specific PC-relative offsets.
- `getExprOpValue()` is the major relocation bridge: it maps `MCSpecifierExpr` forms to `Mips::fixup_*` kinds, with mode-sensitive selection between standard MIPS and microMIPS fixups.
- Integration role: emits raw instruction words and fixup records consumed by asm backend/object writer.
- Risks: there is a tight contract with generated `MipsGenMCCodeEmitter.inc`, `MipsFixupKinds.h`, and `MipsAsmBackend.cpp`. Incorrect late-lowering or offset biasing will usually surface only as runtime misdecode or linker errors.
- Study note: `addFixup()` and the branch-target helpers are the shortest path to understanding MIPS PC-relative relocation conventions.
