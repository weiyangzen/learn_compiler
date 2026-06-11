# Research: sources/llvm-project/llvm/lib/Target/PowerPC/Disassembler/PPCDisassembler.cpp

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/Disassembler/PPCDisassembler.cpp`
- Purpose: decodes PowerPC machine code bytes into `MCInst`s, handling endianness, prefixed 8-byte instructions, SPE variants, register classes, branch immediates, and specialized displacement encodings.
- Important symbols: `PPCDisassembler`, `getInstruction`, `decodeRegisterClass`, `Decode*RegisterClass` helpers, `decodeDisp*`, `decodeCRBitMOperand`, and generated `PPCGenDisassemblerTables.inc`.
- Dependencies: `PPCMCTargetDesc.h` register arrays/macros, `MCDecoder`, `MCDisassembler`, `MCDecoderOps`, and subtarget feature checks.
- Integration: `LLVMInitializePowerPCDisassembler` registers BE and LE creators for all four PowerPC targets. `getInstruction` chooses the correct decoder table based on prefix support and SPE support.
- Risks: decoder ordering matters: prefixed decode is tried first, then SPE, then generic 32-bit. Many helper functions assume exact encoding conventions, so table/encoding mismatches would surface as silent misdecodes rather than parser-like diagnostics.
- Study notes: prefixed instructions are reconstructed from two 32-bit words because the architectural prefix/base layout is semantically one 8-byte instruction even though memory layout is split.
