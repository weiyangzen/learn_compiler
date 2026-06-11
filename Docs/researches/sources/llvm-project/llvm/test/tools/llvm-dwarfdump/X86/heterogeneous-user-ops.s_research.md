# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/heterogeneous-user-ops.s

Source group: `group-006999-181a144dc947`
Grouped report: `Docs/researches/groups/group-006999-181a144dc947_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/heterogeneous-user-ops.s`
Purpose: validates decoding of LLVM-specific user DWARF ops embedded in CFA expressions inside `.eh_frame`. Important content is the series of `.cfi_escape` records that spell `DW_OP_LLVM_form_aspace_address`, `push_lane`, `offset_uconst`, `aspace_bregx`, `extend`, `select_bit_piece`, and related ops. Dependencies are assembler CFI emission and `llvm-dwarfdump --debug-frame`; integration role is ABI/binary-tooling coverage for LLVM-private unwind expression opcodes. Risk/study note: the byte sequences are opaque by inspection, so this file is mainly useful as a known-good opcode catalog.
