# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430TargetMachine.cpp

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430TargetMachine.cpp`
Top-level target-machine implementation and pass pipeline. It registers the target, initializes asm-printer/isel passes, creates `MSP430MachineFunctionInfo`, defaults relocation/code model choices, and schedules atomic expansion, DAG isel, and pre-emit branch selection; integration-wise this is the backend entry point that ties IR/codegen/MC layers together.
