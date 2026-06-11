# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/DisassemblerHelper.h

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/DisassemblerHelper.h`
- Purpose: small helper wrapper for decoding bytes into `MCInst` and printing assembly text.
- Important symbols:
  - `printInst()` uses target printer and subtarget info.
  - `decodeInst()` delegates to `MCDisassembler::getInstruction()`.
- Dependencies: LLVM MC disassembly/printing classes.
- Integration role: used by benchmark preview/debug tooling, not by main measurement logic.
