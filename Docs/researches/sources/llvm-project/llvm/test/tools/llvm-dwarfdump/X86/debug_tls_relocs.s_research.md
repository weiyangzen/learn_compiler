# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_tls_relocs.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_tls_relocs.s`
- Purpose/role: checks TLS relocation expressions in `DW_AT_location` are rendered without errors for both 8-byte and 4-byte constants.
- Key points: two variables use `DW_OP_const8u/const4u` followed by `DW_OP_GNU_push_tls_address`, with `tdata*@DTPOFF` relocations supplying values. This is ABI-relevant because relocations shape expression operands.
