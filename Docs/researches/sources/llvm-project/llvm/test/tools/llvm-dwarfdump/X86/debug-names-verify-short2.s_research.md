# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-short2.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-short2.s`
- Purpose/role: negative parser test where the `.debug_names` header claims an augmentation string but the contribution ends during that read.
- Key points: the augmentation length is `8` but only `"short"` is present. It isolates augmentation parsing from later abbrev or entry handling.
