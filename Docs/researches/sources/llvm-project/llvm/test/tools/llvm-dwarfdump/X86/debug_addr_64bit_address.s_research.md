# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_64bit_address.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_addr_64bit_address.s`
- Purpose/role: positive dump test for `.debug_addr` with 64-bit address entries.
- Key points: the CU is x86_64, address size is `8`, and the table contains two `.quad` entries larger than 32 bits. Study it as the straightforward 64-bit counterpart to `debug_addr.s`.
