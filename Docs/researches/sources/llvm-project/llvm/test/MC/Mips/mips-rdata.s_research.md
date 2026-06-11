# Research: sources/llvm-project/llvm/test/MC/Mips/mips-rdata.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-rdata.s`
- Purpose/coverage: object-section test that `.rdata` input is normalized to ELF `.rodata` with `SHT_PROGBITS` and only `SHF_ALLOC`.
- Integration/risk/study notes: depends on `llvm-readobj -S`; small but ABI-significant, since wrong section naming/flags affects linker treatment and constant-data placement.
