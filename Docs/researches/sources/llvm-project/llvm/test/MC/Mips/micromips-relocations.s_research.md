# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-relocations.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-relocations.s`
- Purpose: broad relocation/fixup matrix for microMIPS addressing and TLS/GOT forms.
- Important symbols/config: checks `%hi/%lo`, `%call16`, `%got`, `%got_disp`, `%got_page`, `%got_ofst`, `%dtprel_hi/lo`, `%tprel_hi/lo`, `%tlsgd`, `%tlsldm`; matches both fixup kinds like `fixup_MICROMIPS_GOT_PAGE` and ELF relocations like `R_MICROMIPS_TLS_LDM`.
- Integration/risk/study notes: this is the central microMIPS relocation contract between parser, fixup classification, and ELF writer.
