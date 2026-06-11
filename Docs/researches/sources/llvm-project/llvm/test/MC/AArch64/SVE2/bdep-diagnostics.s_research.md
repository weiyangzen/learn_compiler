# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/bdep-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bdep-diagnostics.s`
Negative diagnostics for bit-permute `bdep`, checking element-width consistency and MOVPRFX incompatibility. The visible feature set is `+sve2,+sve-bitperm`, so the file also couples instruction parsing to optional bitperm extension gating.
