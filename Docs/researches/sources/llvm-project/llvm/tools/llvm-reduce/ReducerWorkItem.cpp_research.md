# Research: sources/llvm-project/llvm/tools/llvm-reduce/ReducerWorkItem.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/ReducerWorkItem.cpp`
Core container logic for the reducible testcase, covering both plain IR (`Module`) and MIR (`MachineModuleInfo`). Major symbols are `ReducerWorkItem::{print,verify,isReduced,clone,writeOutput,readBitcode,writeBitcode}`, `parseReducerWorkItem`, MIR cloning helpers (`cloneMF`, `cloneFrameInfo`, `cloneMemOperands`, `cloneJumpTableInfo`), and the IR/MIR complexity scorers used to measure reduction progress. It depends heavily on LLVM IR, bitcode, pass-manager, MIR parser/printer, and target initialization APIs; integration-wise it is the bridge between file parsing, temporary file emission, verifier gating, and delta-pass cloning. Main risks are incomplete MIR cloning support guarded by `report_fatal_error`, shared `Module` reuse during MIR reductions, and heuristics in complexity scoring that are not semantic size metrics; good study targets are the unsupported MIR properties/TODOs and how ThinLTO metadata is preserved on bitcode round-trips.
