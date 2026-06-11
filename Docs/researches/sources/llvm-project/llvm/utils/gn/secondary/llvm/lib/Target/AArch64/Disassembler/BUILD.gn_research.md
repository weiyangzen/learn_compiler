# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AArch64/Disassembler/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/AArch64/Disassembler/BUILD.gn`
Purpose: builds `LLVMAArch64Disassembler`. Key symbols: `AArch64GenDisassemblerTables`; sources include core disassembler and external symbolizer. Dependencies: MC, MCDisassembler, Support, AArch64 desc/info/utils. Integration: target disassembly for tools. Risks/study: presence of external symbolizer hints at richer symbol-resolution integration than some other targets.
