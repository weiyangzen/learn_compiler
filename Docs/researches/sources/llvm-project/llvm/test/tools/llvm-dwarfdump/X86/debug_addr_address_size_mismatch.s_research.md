# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_address_size_mismatch.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_address_size_mismatch.s`
- Purpose/role: warning-path test when a `.debug_addr` table’s encoded address size conflicts with the CU address size.
- Key points: the first table says addr size `8` while the CU says `4`; the second table matches and should still dump normally. Integration role: shows mismatches are warned but not fatal to section dumping.
