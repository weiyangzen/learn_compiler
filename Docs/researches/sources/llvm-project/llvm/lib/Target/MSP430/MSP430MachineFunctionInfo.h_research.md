# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430MachineFunctionInfo.h

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430MachineFunctionInfo.h`
Stores MSP430-specific per-function state: callee-saved frame size, return-address frame index, varargs frame index, and the synthetic sret return register. This state is shared by frame lowering and call/return lowering, so ABI/frame bugs often trace back to how these fields are initialized and consumed.
