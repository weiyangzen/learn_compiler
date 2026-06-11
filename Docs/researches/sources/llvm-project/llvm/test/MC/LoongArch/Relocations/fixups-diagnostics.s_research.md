# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/fixups-diagnostics.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/fixups-diagnostics.s`
Purpose: negative coverage for branch fixup validation. It checks 4-byte alignment requirements and range limits for B16, B21, and B26-style branches using deliberately misaligned labels and oversized `.space` gaps. Role: protects early assembler diagnostics for PC-relative branch immediates. Study note: the error ranges in the messages reveal the signed span each branch encoding supports.
