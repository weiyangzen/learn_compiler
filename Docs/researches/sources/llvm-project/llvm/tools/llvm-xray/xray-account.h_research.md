# Research: sources/llvm-project/llvm/tools/llvm-xray/xray-account.h

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-xray/xray-account.h`
Purpose: declares `LatencyAccountant`, the trace-to-latency accumulator used by `xray-account.cpp`.

Important symbols/configuration:
- `FunctionLatencyMap`, `PerThreadMinMaxTSCMap`, `PerCPUMinMaxTSCMap` define the main aggregates.
- `FunctionStack` stores active `(FuncId, TSC)` frames per thread.
- `FunctionStack::RecursionStatus` encodes recursion depth plus a recursion flag.
- Constructor captures a `FuncIdConversionHelper` reference and flags for recursive-only accounting and sibling-call deduction.

Dependencies/integration:
- Uses LLVM containers (`DenseMap`, `SmallVector`), `raw_ostream`, and XRay record/header types.
- Export methods require `XRayFileHeader` so cycle-frequency normalization can happen at print time.

Risks:
- `FuncIdHelper` is stored by reference, so lifetime must exceed the accountant.
- `RecursionDepth` is optional; callers must understand when recursion tracking is enabled.
- `exportStats` is only declared here; behavior depends on the `.cpp` implementation.

Study notes:
- The API separates record ingestion from output formatting cleanly, which makes the class reusable across text/CSV frontends.
