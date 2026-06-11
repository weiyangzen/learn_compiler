# Research: sources/llvm-project/llvm/test/MC/LoongArch/Misc/no-aliases.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Misc/no-aliases.s`
Purpose: tests the no-alias disassembly/printing mode for both assembly output and object disassembly. Important symbols are `move` and `ret`, which must print as canonical `or` and `jirl`, plus the combined `-M no-aliases,numeric` mode. Role: protects user-facing printer flags and alias suppression. Study note: it shows the same option path works in assembler output and objdump disassembly.
