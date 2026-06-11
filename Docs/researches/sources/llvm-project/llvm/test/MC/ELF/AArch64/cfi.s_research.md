# Research: sources/llvm-project/llvm/test/MC/ELF/AArch64/cfi.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/AArch64/cfi.s`
Purpose: exhaustive AArch64 ELF CFI test for `.eh_frame` generation, many `.cfi_personality` encodings, LSDA encodings, tagged/B-key frames, and parser diagnostics. Important directives are `.cfi_startproc`, `.cfi_b_key_frame`, `.cfi_mte_tagged_frame`, many personality values, `.cfi_sections`, and large relocation/data checks; integration is DWARF CFI emission plus AArch64 relocation-kind selection, with high risk around exact augmentation strings and relocation width matching the encoding nibble.
