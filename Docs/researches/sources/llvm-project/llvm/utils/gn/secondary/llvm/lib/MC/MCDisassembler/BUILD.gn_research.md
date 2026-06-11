# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/MC/MCDisassembler/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/MC/MCDisassembler/BUILD.gn`
Purpose: defines `LLVMMCDisassembler`. Key symbols: generic disassembler, external symbolizer, relocation info, symbolizer support. Dependencies: `MC`, `Support`, `TargetParser`. Integration: reused by target disassemblers and tools like objdump, exegesis, and CFI verifier. Risks/study: generic-vs-target responsibilities are split here vs per-target `Disassembler` libs.
