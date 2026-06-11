# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-max-min-pairwise.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-max-min-pairwise.s`
Purpose: exercises pairwise max/min instructions for integer and FP domains, including `fmaxp/fminp` and NaN-handling `fmaxnmp/fminnmp`. Important config is `+neon,+fullfp16` to permit half-precision FP cases; dependencies are encoding checks only. Integration role is differentiating pairwise reductions from elementwise max/min and locking down signed/unsigned vs FP opcode families; risk is absence of alias/disassembly checks and no scalar pairwise reduction forms. Study note: this file pairs naturally with `neon-max-min.s` to compare pairwise vs elementwise opcode layouts.
