# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st4h-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st4h-diagnostics.s`
Negative test for `st4h`, covering multiples-of-4 VL offsets `[-32,28]`, `lsl #1` scalar offsets, restricted predicates, exact four-register list count, sequential stride, and `movprfx` incompatibility. The file explicitly documents class-mismatch and underfilled/overfilled list failures for halfword structured stores.
