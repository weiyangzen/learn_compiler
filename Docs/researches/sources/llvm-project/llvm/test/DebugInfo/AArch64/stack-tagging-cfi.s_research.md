# Research: sources/llvm-project/llvm/test/DebugInfo/AArch64/stack-tagging-cfi.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/AArch64/stack-tagging-cfi.s`
Checks that `.cfi_mte_tagged_frame` causes the EH-frame augmentation string to include `G` (`"zRG"`). This is a focused integration test for AArch64 MTE unwind metadata.
