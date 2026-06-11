# Research: sources/llvm-project/llvm/test/MC/AArch64/cfi_val_offset.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/cfi_val_offset.s`
Purpose: verifies `.cfi_val_offset` emission and resulting DWARF frame rules. Key directives are `.cfi_def_cfa`, `.cfi_val_offset wsp, 0`, and `.cfi_register`; integration spans assembler text output plus `llvm-dwarfdump --debug-frame`, and the study point is the distinction between `val_offset` and ordinary saved-location rules.
