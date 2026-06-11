# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/SchedClassResolution.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SchedClassResolution.cpp`
- Purpose: resolves LLVM scheduling classes into analysis-friendly forms and idealized processor-resource pressure points.
- Important symbols:
  - `getNonRedundantWriteProcRes()` removes purely redundant super-resource usage from sched model data.
  - `distributePressure()` and `computeIdealizedProcResPressure()` derive an even distribution over proc-resource subunits/groups.
  - `ResolvedSchedClass::resolveSchedClassId()` resolves variant sched classes using a concrete `MCInst`.
  - `ResolvedSchedClass::getAsPoint()` converts sched-model info into synthetic benchmark points for latency, uops, or inverse throughput comparison.
- Dependencies: LLVM sched model/MCA support, `BenchmarkResult`.
- Integration role: bridges static scheduling metadata and measured clustering/analysis.
- Risks:
  - `AcquireAtCycle > 0` is asserted unsupported.
  - Proc-resource group distribution is an idealization, not a true hardware prediction.
- Study notes: this file explains how exegesis turns LLVM’s denormalized sched data into comparable measurement-space points.
