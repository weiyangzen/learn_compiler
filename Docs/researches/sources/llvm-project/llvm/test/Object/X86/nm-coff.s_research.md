# Research: sources/llvm-project/llvm/test/Object/X86/nm-coff.s

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/X86/nm-coff.s`
Purpose: verifies that a weak symbol in COFF is reported as `WeakExternal` by `llvm-readobj`. Important visible code is the RIP-relative load from `foo`, `.weak foo`, and the expected symbol-table fields `Section: IMAGE_SYM_UNDEFINED (0)` and `StorageClass: WeakExternal (0x69)`. Study note: this is specifically about symbol metadata, not code generation.
