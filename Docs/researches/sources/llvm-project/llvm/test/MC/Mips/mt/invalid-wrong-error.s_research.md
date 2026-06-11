# Research: sources/llvm-project/llvm/test/MC/Mips/mt/invalid-wrong-error.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mt/invalid-wrong-error.s`
- Purpose/coverage: documents current poor diagnostics for malformed `mftr`/`mttr` syntax under MT, expecting `unexpected token in argument list`.
- Notes: Like the MIPS r6 wrong-error files, this is a known-issue baseline rather than ideal behavior. It specifically targets memory-like `0($4)` misuse in place of register operands.
