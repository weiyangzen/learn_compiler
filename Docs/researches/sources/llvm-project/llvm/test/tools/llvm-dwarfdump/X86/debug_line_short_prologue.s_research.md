# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_line_short_prologue.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_line_short_prologue.s`
- Purpose/role: parameterized negative tests for truncated DWARF5 line-table prologue file-table descriptors and entries.
- Key points: `CASE` progressively adds bytes so failures move from missing descriptor bytes to malformed ULEBs to a fully valid file entry. Good study material for where DWARF5 prologue parsing splits descriptor-format errors from content-entry errors.
