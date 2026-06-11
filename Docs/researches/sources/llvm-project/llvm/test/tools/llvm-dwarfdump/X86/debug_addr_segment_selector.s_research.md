# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_segment_selector.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_segment_selector.s`
- Purpose/role: negative test for unsupported nonzero segment selector size in `.debug_addr`.
- Key points: header uses `segment_selector_size = 1`, which dwarfdump currently rejects. Study note: the TODO comment signals a future expansion point in parser capability.
