# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/saddv.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/saddv.s`
Positive `saddv` coverage; it exercises legal reductions from `z31.b/.h/.s` into `d0`, plus standard feature and unknown-disassembly checks. Integration role is reduction-op encoding lock; study note: there is intentionally no `.d` source form.
