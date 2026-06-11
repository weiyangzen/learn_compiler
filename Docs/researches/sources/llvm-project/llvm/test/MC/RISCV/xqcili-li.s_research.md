# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcili-li.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcili-li.s`
Alias-behavior test for the generic `li` pseudo when `+xqcili` is enabled versus plain RV32. It proves certain immediates are lowered to `qc.li` or `qc.e.li`, while standard RV32 falls back to `addi`, `lui`, or `lui+addi`. Integration role is pseudo-instruction selection coverage. Risk: pseudo expansion policies can shift as cost models change. Study note: the thresholds shown here make this file a practical summary of when Qualcomm large-immediate instructions are preferred.
