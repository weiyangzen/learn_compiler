# Research: sources/llvm-project/llvm/test/MC/ARM/mve-vpt.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-vpt.s`
Purpose: checks VPT block semantics: predicated instruction forms must appear inside a matching `vpt*` block, non-predicable instructions are rejected inside VPT/IT, and different VPT mask patterns (`vpteee`, `vptttt`, `vptete`) encode correctly. Dependencies/integration: it ties together generic MVE predication syntax with downstream instruction families, and the main risk is stateful parsing/order dependence, which is why FP-sensitive `NOFP-NOT` cases are isolated at the end.
