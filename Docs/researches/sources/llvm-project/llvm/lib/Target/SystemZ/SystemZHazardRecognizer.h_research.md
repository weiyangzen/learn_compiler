# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZHazardRecognizer.h

Source group: `group-006590-7c2ef78d575e`
Grouped report: `Docs/researches/groups/group-006590-7c2ef78d575e_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZHazardRecognizer.h`
- Purpose: declares per-basic-block scheduling state for the SystemZ hazard recognizer.
- Important symbols/configuration: state fields are `CurrGroupSize`, `CurrGroupHas4RegOps`, `ProcResourceCounters`, `CriticalResourceIdx`, `LastFPdOpCycleIdx`, `GrpCount`, and `LastEmittedMI`; public hooks are `getHazardType`, `Reset`, `EmitInstruction`, `emitInstruction`, `groupingCost`, `resourcesCost`, `copyState`, and cached `getSchedClass`.
- Integration role: sits between `MachineScheduler`/`ScheduleHazardRecognizer` and SystemZ-specific scheduling strategy, exposing both hard hazard queries and soft cost heuristics.
- Dependencies: pulls in `SystemZSubtarget`, `MachineFunction`, `MachineScheduler`, `ScheduleHazardRecognizer`, and MC scheduling metadata.
- Risks/study notes: the header makes the state machine easy to map before reading the implementation. Pay attention to the distinction between scheduled `SUnit` inputs and raw `MachineInstr` advancement, since the latter is how state survives across unscheduled instructions and predecessor blocks.
