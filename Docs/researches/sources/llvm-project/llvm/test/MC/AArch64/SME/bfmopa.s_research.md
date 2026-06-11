# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/bfmopa.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/bfmopa.s`
Positive encoding regression for `bfmopa`, spanning register extremes and mixed predicate selections with exact byte checks. The file anchors the legal BF16 matrix outer-product syntax and confirms feature gating under plain `+sme`. Main risk is confusion with `bfmops`, since the operand shape is identical and only the opcode differs.
