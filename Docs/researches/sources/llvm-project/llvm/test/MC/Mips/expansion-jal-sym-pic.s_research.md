# Research: sources/llvm-project/llvm/test/MC/Mips/expansion-jal-sym-pic.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/expansion-jal-sym-pic.s`
Very large macro-expansion matrix for `jal symbol` in PIC mode across ABI widths, `+xgot`, and microMIPS, with both streamer and ELF-object checks. Important behaviors are selection among `%call16`, `%got`, `%got_disp`, `%call_hi/%call_lo`, `%got_hi/%got_lo`, addition of constant offsets, and emission of `.reloc ... R_MIPS_JALR` or `R_MICROMIPS_JALR`. Integration role is central coverage for ABI-aware call-sequence lowering; major risk is complexity and numerous `FIXME` sections documenting forward-local inconsistencies or unimplemented ideal forms.
