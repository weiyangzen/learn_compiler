# Research: sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips32.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips32.s`
- Purpose/coverage: MIPS32-specific invalid-on-MIPS1 checks, mainly `sync` subtypes and non-zero selectors on `mfc0/mtc0/mfc2/mtc2`.
- Integration/risk/study notes: study note is that selector validation is ISA-sensitive: on pre-MIPS32 ISAs the selector must be zero rather than merely feature-gated.
