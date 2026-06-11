# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSiFiveP800.td

Source group: `group-006575-a0e5a8c46d97`
Grouped report: `Docs/researches/groups/group-006575-a0e5a8c46d97_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSiFiveP800.td`
- Purpose: scheduling model for SiFive P800, structurally similar to P600 but with a wider scalar core and a simpler, more uniform RVV model.
- Important symbols/configuration: `SiFiveP800Model` sets `IssueWidth=6`, `MicroOpBufferSize=288`, `LoadLatency=4`, `MispredictPenalty=9`, and adds `HasVendorXSfvqmaccdod` to unsupported features. Resources include six integer queues, an extra load-only port (`SiFiveP800LD`), and two vector execution resources. Helper classes are fewer: `SiFiveP800GetLMulCycles`, `SiFiveP800GetCyclesSegmented`, and `SiFiveP800VSM3CCycles`.
- Dependencies: same shared RISC-V scheduler macros and generated write/read classes as P600. This file also depends on standard pseudo names matched via `InstRW`, but far פחות custom pseudo remapping than P600.
- Integration role: provides backend scheduling data for a newer SiFive core, covering scalar integer/FP, atomics, Zfa scalar ops (`WriteFRound*`, `WriteFLI*`), RVV, and vector crypto. Compared with P600, more vector ops are mapped directly onto generic vector resources instead of dedicated mask/crypto aliases.
- Risks: vector load/store section is explicitly marked optimistic and “still being improved”; `CompleteModel = false`; complex vector reductions, slides, and crypto appear modeled with broad formulas rather than measured per-op tables.
- Study notes: the easiest way to compare P800 to P600 is resource topology and special cases. P800 widens scalar issue, adds a third load path, simplifies many vector latencies, and removes many of P600’s bespoke reduction/slide helper classes.
