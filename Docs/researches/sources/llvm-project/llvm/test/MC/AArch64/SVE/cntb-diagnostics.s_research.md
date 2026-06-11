# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cntb-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cntb-diagnostics.s`
Negative test for scalar `cntb`, validating that the result must be an `x` register, `mul` immediates are `[1,16]`, and predicate-pattern operands reject bad numeric and symbolic forms. It exercises the parser for SVE pattern operands (`all`, `pow2`, numeric patterns) rather than vector typing.
