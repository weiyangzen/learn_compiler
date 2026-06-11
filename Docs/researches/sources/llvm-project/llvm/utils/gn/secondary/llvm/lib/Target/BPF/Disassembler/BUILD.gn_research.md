# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/BPF/Disassembler/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/BPF/Disassembler/BUILD.gn`
Purpose: builds `LLVMBPFDisassembler`. Key symbols: `BPFGenDisassemblerTables`, `BPFDisassembler.cpp`. Dependencies: MC, MCDisassembler, Support, BPF desc. Integration: target disassembly. Risks/study: TargetInfo is not listed here, so MC descriptor likely contains enough registration info.
