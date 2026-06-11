# Research: sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips32.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips32.s`
- Purpose/coverage: MIPS32-on-MIPS2 negative suite covering `clo/clz`, `deret/eret`, `jr.hb/jalr.hb`, multiply-add family, conditional moves, `mul`, selector rules, `sync` subtype, and non-zero `fcc` diagnostics.
- Integration/risk/study notes: strong integration test for the boundary between pre-MIPS32 and MIPS32 semantics; several lines verify that the assembler emits specialized diagnostics (`selector must be zero`, `s-type must be zero`) rather than only generic feature errors.
