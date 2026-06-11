# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/bfmops.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/bfmops.s`
Positive encoding coverage for `bfmops`, using the same operand matrix as `bfmopa.s` to isolate opcode differences. Integration role is binary regression for the second BF16 matrix outer-product opcode. Study note: this pair is useful when tracing which opcode bit distinguishes accumulate-from-product versus the alternate BF16 matrix semantic.
