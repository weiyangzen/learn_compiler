# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_address_size_not_multiple.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_address_size_not_multiple.s`
- Purpose/role: negative test for table payload size not divisible by `address_size`.
- Key points: unit length leaves 7 bytes of data for 4-byte addresses, so parsing must fail after printing the section banner. This isolates table-body sizing checks.
