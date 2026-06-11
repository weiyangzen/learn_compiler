# Research: sources/llvm-project/llvm/test/MC/Mips/msa/invalid-64.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/invalid-64.s`
- Purpose/coverage: MSA negative test in `mips64r2` mode covering `dlsa`/`lsa` shift-range errors, vector element index bounds for `insve.*` and `sldi.*`, immediate bounds for `sat_*`, `shf.*`, `srari.*`, `srlri.*`, and the requirement that the source element in `insve.*` be `[0]`.
- Notes: This is the 64-bit companion to the larger MSA invalid suite. It mixes generic scalar MIPS instructions with MSA element syntax, which is useful when debugging operand-class overlap.
