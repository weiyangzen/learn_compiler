# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-compare.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-compare.s`
Purpose: scalar integer compare-mask coverage for equality, relational, zero-comparison, and bit-test forms (`cmeq/cmhs/cmge/cmhi/cmgt/cmle/cmlt/cmtst`). Important symbols are immediate-zero aliases and the mix of signed vs unsigned comparisons; config is `+neon`. Integration role is scalar predicate-generation coverage in the AdvSIMD register domain; risk is that only `d` forms are sampled here. Study note: immediate-zero comparisons are especially important because they exercise distinct parser paths from register-register compares.
