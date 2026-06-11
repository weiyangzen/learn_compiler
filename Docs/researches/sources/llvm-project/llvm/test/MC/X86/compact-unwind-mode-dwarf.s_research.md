# Research: sources/llvm-project/llvm/test/MC/X86/compact-unwind-mode-dwarf.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/compact-unwind-mode-dwarf.s`
Purpose: verify unsupported unwind directives fall back from compact unwind to DWARF mode. Important symbols/config: `.cfi_escape 0x2e, 0x10` producing `DW_CFA_GNU_args_size`, and expected compact encoding `0x04000000` for both `_f` and `_g`. Integration role: checks the decision boundary between compact unwind and `.eh_frame`; risk/study note: small file, but it documents a critical fallback rule.
