# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips32-wrong-error.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips32-wrong-error.s`
- Purpose/coverage: regression test for MIPS32r6 mode on a 32-bit triple where COP2 branch forms (`bc2f`, `bc2fl`, `bc2t`, `bc2tl`) are rejected, but currently with the wrong diagnostic: `unknown instruction`.
- Notes: This is intentionally documenting a known diagnostic-quality bug, not desired final behavior. Integration-wise it prevents accidental diagnostic churn while the parser/feature predicate issue remains unresolved.
