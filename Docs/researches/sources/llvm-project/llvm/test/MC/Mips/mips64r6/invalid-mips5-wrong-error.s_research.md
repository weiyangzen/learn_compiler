# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips5-wrong-error.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips5-wrong-error.s`
- Purpose/coverage: documents current wrong diagnostics for paired-single/MIPS V instructions (`abs.ps`, `alnv.ps`, `bc1any*`, many `c.*.ps`, `mov*.ps`, `madd.ps`, `nmadd.ps`, etc.) under `mips64r6`; all are checked as `unknown instruction`.
- Notes: This is a pure diagnostic-baseline file, valuable when working on mnemonic recognition vs feature gating. The large instruction spread shows the issue is broad across paired-single parsing, not a single opcode family.
