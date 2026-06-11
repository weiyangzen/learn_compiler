# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/reg-move-elimination-2.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/reg-move-elimination-2.s`
Broader move survey across MMX and XMM move mnemonics after `pxor`/`xorps`, covering aligned, unaligned, integer, and packed-data spellings. Integration role is to pin which encodings behave as simple rename-friendly moves versus ordinary executed moves; risk: not all move spellings share the same port distribution.
