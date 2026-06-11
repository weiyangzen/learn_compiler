# Research: sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-bti.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-bti.s`
Purpose: isolates the BTI feature-bit subsection encoding. It depends on `.aeabi_subsection aeabi_feature_and_bits, optional, uleb128` and `Tag_Feature_BTI/PAC/GCS`; integration is public AEABI attribute emission, with risk that zero-valued sibling tags are omitted or reordered unexpectedly.
