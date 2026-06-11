# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/DW_OP_LLVM_user.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/DW_OP_LLVM_user.s`
Tiny `.eh_frame` test for LLVM-private DWARF opcodes in CFA expressions. It emits two `DW_CFA_expression` records via `.cfi_escape`: one undecodable `0xe9 00` pair and one `DW_OP_LLVM_user DW_OP_LLVM_nop`, checking both the error path and recognized LLVM-user opcode rendering. Dependencies are on `.eh_frame` parsing rather than `.debug_info`. Study note: it intentionally uses CFI as a vehicle for opcode decoding, not source-level debug info.
