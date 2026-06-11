# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_rela.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_rela.s`
- Purpose/role: relocation-handling test proving address table entries are read with relocation resolution, not raw bytes.
- Key points: the `.debug_addr` table contains a relocatable `.quad .Lfoo`, and the expected dump shows resolved address `0x2a`. This is ABI/tooling-relevant because RELA processing changes interpreted DWARF values.
