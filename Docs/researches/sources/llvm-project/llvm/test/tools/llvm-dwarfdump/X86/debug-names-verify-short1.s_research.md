# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-short1.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-short1.s`
- Purpose/role: negative parser test for a `.debug_names` header truncated before all fixed fields are available.
- Key points: only the early header words are present, so the parser should fail at a precise offset. This is useful for boundary-check coverage, not semantic validation.
