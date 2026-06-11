# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/others.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/others.s`
Purpose: tests mixed “other” integer/vector operations: merge, slide up/down, slide1 up/down, gather, gather-ei16, and compress. Important configuration uses `--M no-aliases`, and several instructions consume `v0` as carry-in/mask rather than `v0.t`. Integration role: covers operand patterns that are more structural than arithmetic, especially mask-controlled merge/compress and index-driven permutes. Risk/study note: these instructions have many overlap constraints enforced elsewhere, so this file is the positive encoding complement to `invalid.s`.
