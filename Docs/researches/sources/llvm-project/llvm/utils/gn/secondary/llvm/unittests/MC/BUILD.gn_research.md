# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/MC/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/MC/BUILD.gn`
Defines generic `MCTests` with MC, MCDisassembler, Support, target registry, and `TargetParser`. Source list covers disassembly, DWARF line/frame handling, printers, and registry behavior. Risk/study: target registration is required even for generic MC tests.
