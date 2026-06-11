# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMemIntrinsicResults.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMemIntrinsicResults.cpp`
- Purpose: machine-level optimization that exploits the fact that libcalls for `memcpy`/`memmove`/`memset` return their destination pointer.
- Important symbols/config: pass `WebAssemblyMemIntrinsicResults`; helper `replaceDominatedUses`; libcall names resolved through `LibcallLoweringInfoWrapper` and `TargetLibraryInfo`.
- Dependencies/integration: requires `LiveIntervals`, `MachineDominatorTree`, `MachineBlockFrequencyInfo`, libcall-lowering metadata, and liveness tracking. It runs on `WebAssembly::CALL` machine ops after lowering to libcalls.
- Behavior notes: rewrites dominated uses of the input destination register to the call result register, extends/shrinks live intervals, and marks kills/deadness accordingly to improve later stackification/local traffic.
- Risks/study notes: correctness depends on signature matching (`from/to` same reg class) and accurate live interval VN reasoning. This is a target-specific analogue of “returned” optimization because LLVM memory intrinsics themselves return `void`.
