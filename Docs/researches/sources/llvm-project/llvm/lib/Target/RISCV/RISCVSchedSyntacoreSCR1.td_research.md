# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSyntacoreSCR1.td

Source group: `group-006575-a0e5a8c46d97`
Grouped report: `Docs/researches/groups/group-006575-a0e5a8c46d97_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSyntacoreSCR1.td`
- Purpose: minimal scheduling model for Syntacore SCR1, specifically `SYNTACORE_SCR1_CFG_RV32IMC_MAX`, with comments noting the base config is effectively similar.
- Important symbols/configuration: `SyntacoreSCR1Model` is single-issue in-order with `IssueWidth=1`, `MicroOpBufferSize=0`, `LoadLatency=2`, `MispredictPenalty=3`, and no FP/vector support. Resources are just `SCR1_ALU`, `SCR1_LSU`, `SCR1_MUL`, `SCR1_DIV`, `SCR1_CFU`.
- Dependencies: uses only standard scalar sched write/read names and shared unsupported-extension multiclasses. No multiclass templating or RVV abstractions here.
- Integration role: provides a tiny scalar timing model for branch, ALU, mul, long-latency div/rem, and fixed-latency memory operations; `COPY` is treated as `WriteIALU`.
- Risks: very coarse-grained; no bypasses beyond zero read-advance declarations, no FP/A/V modeling, and memory latency assumes TCM-backed behavior per the comment.
- Study notes: this is the simplest baseline in the set. It is useful for understanding LLVM’s scheduler file structure before reading the larger templated or RVV-heavy models.
