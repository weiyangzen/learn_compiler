# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-large-model.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-large-model.s`
Verifies large-code-model unwind section encoding on x86-64 and PowerPC64LE, showing different `.eh_frame` section types/contents. It depends on target-specific unwind formats and is a strong regression check for 64-bit address fields becoming zeroed placeholders in large model.
