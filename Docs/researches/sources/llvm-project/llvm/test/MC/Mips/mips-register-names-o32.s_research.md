# Research: sources/llvm-project/llvm/test/MC/Mips/mips-register-names-o32.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-register-names-o32.s`
- Purpose/coverage: positive alias-mapping test for o32 GPR names by checking the encoded register number in `addiu`; includes uppercase `$AT` and the `$fp`/`$s8` alias.
- Integration/risk/study notes: this is effectively a register-name lookup table test for the assembler/parser; because every line isolates one alias, it is a good quick reference for ABI-specific naming conventions.
