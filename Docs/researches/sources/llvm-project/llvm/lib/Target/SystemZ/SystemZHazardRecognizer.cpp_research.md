# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZHazardRecognizer.cpp

Source group: `group-006590-7c2ef78d575e`
Grouped report: `Docs/researches/groups/group-006590-7c2ef78d575e_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZHazardRecognizer.cpp`
- Purpose: implements a SystemZ scheduling hazard recognizer that models decoder grouping and processor-resource pressure, not just structural hazards.
- Important symbols/configuration: hidden CLI knob `procres-cost-lim` sets when a processor resource becomes “critical”; `Reset`, `nextGroup`, `fitsIntoCurrentGroup`, `groupingCost`, and `resourcesCost` are the main state/update and scoring routines; `LastFPdOpCycleIdx` tracks spacing of unbuffered FPd operations; `emitInstruction(MachineInstr*, bool)` advances state for non-scheduled instructions too.
- Decoder-group model: groups hold up to 3 uops, with special handling for cracked/expanded instructions (`BeginGroup`, `EndGroup`, multi-uop classes) and for instructions with 4 register operands, which cannot occupy the last slot in a group.
- Resource model: `ProcResourceCounters` accumulate `ReleaseAtCycle` usage per sched resource; `CriticalResourceIdx` marks the most congested buffered resource once it passes the threshold; unbuffered resources are treated specially, with `isFPdOpPreferred_distance` preferring a 3-slot modulo-6 spacing across processor sides.
- Dependencies/integration: relies on `TargetSchedModel`, `MCSchedClassDesc`, `SUnit`, `MachineInstr`, and `SystemZInstrInfo`; intended for the SystemZ scheduler/post-RA strategy and can carry state across CFG edges with `copyState`.
- Risks: heuristics are microarchitecture-shaped and commentarily tied to z13-style grouping; branch/return/trap handling is explicit and narrow (`isBranchRetTrap`); call emission fully resets internal state, which is safe but pessimistic; correctness depends on accurate scheduling-model metadata such as `BeginGroup`, `EndGroup`, `NumMicroOps`, `BufferSize`, and proc-resource descriptions.
- Study notes: read `EmitInstruction` and `groupingCost/resourcesCost` together. The recognizer is less about “stall or no stall” than about influencing candidate ranking with target-specific packing and port-balance heuristics.
