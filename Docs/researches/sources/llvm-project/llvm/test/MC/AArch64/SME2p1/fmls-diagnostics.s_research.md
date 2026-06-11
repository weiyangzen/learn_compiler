# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmls-diagnostics.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmls-diagnostics.s`
Negative twin of `fmla-diagnostics.s` for subtracting multiply-accumulate. The validation axes are the same: list size/alignment, restricted indexed-vector registers, selector register range, selector immediates, suffix legality, and lane bounds. Study note: it exists separately because `fmls` has different opcode bits even though the parser contract is nearly identical.
