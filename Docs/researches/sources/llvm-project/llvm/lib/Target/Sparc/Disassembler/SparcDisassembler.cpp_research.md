# Research: sources/llvm-project/llvm/lib/Target/Sparc/Disassembler/SparcDisassembler.cpp

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/Disassembler/SparcDisassembler.cpp`
- Purpose: converts 32-bit instruction words into `MCInst` for SPARC V8/V9 and little-endian `sparcel`.
- Important symbols: `SparcDisassembler`, register decoder tables for integer/FP/double/quad/coproc/condition/state regs, `DecodeCall`, `DecodeSIMM5`, `DecodeSIMM13`, `DecodeDisp`, `readInstruction32`, `getInstruction`.
- Dependencies/integration: relies on generated `SparcGenDisassemblerTables.inc`, MC decoder utilities, endian-aware instruction fetch, and target registration via `LLVMInitializeSparcDisassembler()`.
- Risks: pair-register decoding differs in strictness (`IntPair` yields `SoftFail` on odd reg numbers, coproc pair does not); quad FP decoder uses `~0U` sentinels for illegal encodings; all instructions are assumed fixed-width 4 bytes.
- Study notes: `getInstruction()` first tries V9/V8-specific tables, then a common table. Symbolic branch/call operands are preferred when `tryAddingSymbolicOperand()` succeeds, otherwise immediates are emitted.
