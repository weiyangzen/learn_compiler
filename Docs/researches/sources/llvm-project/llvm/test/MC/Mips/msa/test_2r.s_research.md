# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_2r.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_2r.s`
- Purpose/coverage: positive encoding suite for two-register MSA operations like `fill.*`, `nloc.*`, `nlzc.*`, and `pcnt.*`.
- Notes: Pure golden-encoding coverage using `-show-encoding`. This is a good entry point for understanding unary/vector-from-scalar instruction encodings before moving to denser 3-operand forms.
