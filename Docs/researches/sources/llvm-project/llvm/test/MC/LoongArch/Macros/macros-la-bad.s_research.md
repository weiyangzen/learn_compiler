# Research: sources/llvm-project/llvm/test/MC/LoongArch/Macros/macros-la-bad.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Macros/macros-la-bad.s`
Purpose: negative coverage for address-load macros. It enforces bare-symbol operands for `la.got`, `la.pcrel`, `la.abs`, requires distinct destination/temp registers for the three-operand `la.pcrel`, and hardcodes `$r4` as the required destination for `la.tls.desc`. Dependencies: assembler diagnostics plus `FileCheck`. Role: guards parser/semantic validation before any relocation is emitted. Study note: these constraints explain several shape assumptions visible in the positive macro tests.
