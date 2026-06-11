# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/reg-move-elimination-3.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/reg-move-elimination-3.s`
AVX-flavored version of the XMM move chain, starting from `vxorps` instead of legacy `xorps`. It verifies that VEX zeroing still feeds the same rename/move behavior and keeps the move chain performance stable.
