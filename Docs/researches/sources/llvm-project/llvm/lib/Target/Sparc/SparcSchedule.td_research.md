# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcSchedule.td

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcSchedule.td`
Purpose: declares itinerary classes and LEON2/3/4 processor itineraries for SPARC scheduling.

Important symbols/configuration: itinerary classes cover generic IU/FPU ops, memory ops, mul/div, traps, ldstub, FP mul/div/sqrt/moves, `smac/umac`, and `stod`. Functional units are `LEONIU` and `LEONFPU`. The three `ProcessorItineraries` blocks assign stage occupancy and latencies.

Dependencies/integration: referenced by instruction defs in `SparcInstrInfo.td` via `InstrItinClass` arguments. Machine scheduling is enabled in `SparcSubtarget`, so these latencies can influence post-isel scheduling on applicable CPUs.

Risks: itinerary-only scheduling is coarse and backend comments elsewhere mention errata/latency hazards not fully modeled here. If CPU features extend beyond LEON families, these tables may be incomplete for other cores visible in the same target.

Study notes: compare latencies across LEON2/3/4 for insight into why some instructions get workaround passes or why `IIC_fpu_fast_instr` is not universally “fast”.
