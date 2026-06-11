# Research: sources/llvm-project/llvm/test/MC/Mips/eh-frame.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/eh-frame.s`
Object-generation test for `.eh_frame` on MIPS/MIPS64, both endian variants and PIC/non-PIC modes. Key configuration axes are `--position-independent`, `--large-code-model`, 32-bit vs 64-bit triples, and checks for relocation type (`R_MIPS_32`, `R_MIPS_64`, `R_MIPS_PC32`) plus DWARF CIE/FDE augmentation bytes (`0B`, `0C`, `1B`) and data-alignment factors. Integration role is ensuring MC emits correct unwind-section relocation model and FDE pointer encoding; notable risk is coupling to exact `llvm-dwarfdump` formatting and current MIPS64 choice of `DW_EH_PE_pcrel|sdata4`.
