# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/X86/MCTargetDesc/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/X86/MCTargetDesc/BUILD.gn`
Purpose: defines `LLVMX86Desc`. Key symbols: dual asm writers, instr/mnemonic/register/subtarget info generators, public generated deps, and sources for ATT/Intel printers, asm backend, object writers, mnemonic tables, shuffle decode, WinCOFF streamer/target streamer. Dependencies: CodeGen, MC, MCDisassembler, Object, Support, TargetInfo, TargetParser. Integration: rich MC descriptor layer for multiple syntaxes and object formats. Risks/study: printer duality and generated mnemonic tables are important entry points.
