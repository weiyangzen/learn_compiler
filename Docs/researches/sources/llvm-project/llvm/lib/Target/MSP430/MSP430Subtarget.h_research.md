# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430Subtarget.h

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430Subtarget.h`
Defines immutable per-target-machine MSP430 state and getters for instruction info, register info, frame lowering, target lowering, and DAG info. Risk: this backend owns a single `Subtarget` instance in `TargetMachine`, so there is no visible per-function subtarget specialization in this subset.
