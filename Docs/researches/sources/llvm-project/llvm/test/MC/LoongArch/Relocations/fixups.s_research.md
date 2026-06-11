# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/fixups.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/fixups.s`
Purpose: verifies that resolvable local fixups are fully applied by the assembler without leaving relocations behind. It covers absolute hi/lo fixups, forward/backward branches, and same-unit `bl` calls, with `CHECK-FIXUP` confirming fixup kind and `CHECK-INSTR` confirming final encoded displacement/immediate. Role: regression test for MCExpr evaluation and fixup application. Study note: `CHECK-REL-NOT: R_LARCH` is the key end-state assertion.
