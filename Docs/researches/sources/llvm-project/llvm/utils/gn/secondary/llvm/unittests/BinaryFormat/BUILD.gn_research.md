# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/BinaryFormat/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/BinaryFormat/BUILD.gn`
Builds `BinaryFormatTests` on `BinaryFormat` and `TargetParser`. Sources cover DWARF, ELF, MachO, MsgPack, SFrame, and file magic. Risk/study: this target exercises pure format-layer code without object readers, so it is useful for low-level spec changes.
