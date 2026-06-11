# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_invalid_addr_size.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_invalid_addr_size.s`
- Purpose/role: negative test for unsupported `.debug_addr` `address_size`.
- Key points: header encodes size `3`, and the expected diagnostic lists the supported sizes `2, 4, 8`. This is a direct validator for header-field admissibility.
