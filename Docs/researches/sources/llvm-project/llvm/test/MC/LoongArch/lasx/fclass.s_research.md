# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/fclass.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/fclass.s`
Purpose: checks floating-classification instructions `xvfclass.{s,d}`. Role: ensures unary FP classification opcodes round-trip through MC and objdump. Study note: useful paired with `flogb.s`, `fsqrt.s`, and reciprocal tests as unary FP-vector coverage.
