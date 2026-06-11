# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchInstPrinter.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchInstPrinter.cpp`
- Purpose: prints `MCInst` as LoongArch assembly syntax.
- Important symbols: hidden CLI flags `loongarch-no-aliases`, `loongarch-numeric-reg`; `applyTargetSpecificCLOption`; `printInst`; `printOperand`; `getRegisterName`.
- Dependencies: auto-generated `LoongArchGenAsmWriter.inc`, `MCInstPrinter` base APIs, `MCAsmInfo::printExpr`.
- Integration role: shared printer for `llvm-mc`, `llc`, and `llvm-objdump`; supports GNU-style `-M no-aliases,numeric`.
- Risks/study notes: alias printing is conditional in multiple places (`PrintAliases`, global opts, `printAliasInstr`); numeric register mode is global static state.
