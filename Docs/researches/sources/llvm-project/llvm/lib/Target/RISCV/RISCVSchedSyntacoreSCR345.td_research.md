# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSyntacoreSCR345.td

Source group: `group-006575-a0e5a8c46d97`
Grouped report: `Docs/researches/groups/group-006575-a0e5a8c46d97_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSyntacoreSCR345.td`
- Purpose: shared TableGen template file covering multiple Syntacore SCR3/SCR4/SCR5 scalar and FP configurations across RV32/RV64 variants.
- Important symbols/configuration: `SyntacoreSchedModel` is the common single-issue in-order base. Reusable multiclasses factor the model into branch (`SCR_Branching`), integer ALU/mul/div, memory, FP memory, atomics, FPU, FDU, unsupported-feature sets, and no-bypass read-advance blocks. Concrete models differ mostly by `LoadLatency`, division latency, and whether FP resources are present.
- Dependencies: depends on shared LLVM sched class names and unsupported multiclasses, but most structure is local via the multiclasses defined at the top of this file. The concrete `let SchedModel = ... in {}` blocks instantiate those templates.
- Integration role: reduces duplication while emitting six concrete machine models: SCR3 RV32/RV64, SCR4 RV32/RV64, and SCR5 RV32/RV64. SCR4/5 add FPU/FDU; SCR5 bumps load latency from 2 to 3.
- Risks: coarse and intentionally incomplete: `CompleteModel=0`, no vector scheduling, unsupported sets are broad, and there is no microarchitectural specialization beyond a few latency constants. FP support is limited to standard scalar FP classes; no half-precision/Zfa modeling appears here.
- Study notes: the main thing to study is the templating strategy. Most behavior differences across chips are data parameters to the same multiclasses, so this file is more about backend maintainability than about one specific core.
