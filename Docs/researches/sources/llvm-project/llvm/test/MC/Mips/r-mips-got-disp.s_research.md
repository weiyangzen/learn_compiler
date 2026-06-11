# Research: sources/llvm-project/llvm/test/MC/Mips/r-mips-got-disp.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/r-mips-got-disp.s`
- Purpose/coverage: object-level relocation test ensuring `%got_disp(shl)` produces an `R_MIPS_GOT_DISP` relocation in a PIC-style MIPS64 function using `%gp_rel`, `%got_page`, `%call16`, and `%got_ofst`.
- Notes: This is a realistic ABI/linker integration sample, not a toy instruction test. It exercises multiple relocation syntaxes in one function, but only `GOT_DISP` is checked explicitly.
