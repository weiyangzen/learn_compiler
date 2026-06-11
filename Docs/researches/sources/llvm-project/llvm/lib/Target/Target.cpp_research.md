# Research: sources/llvm-project/llvm/lib/Target/Target.cpp

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/Target.cpp`
- Purpose: implements common target-library initialization and the C API for `DataLayout`/target-data queries.
- Important symbols/config: `initializeTarget()`, `LLVMCreateTargetData`, `LLVMDisposeTargetData`, size/alignment/pointer-size query wrappers, and `LLVMAddTargetLibraryInfo`.
- Dependencies/integration: bridges C API types to C++ `DataLayout`, `TargetLibraryInfoImpl`, `Module`, and pass manager wrappers.
- Risks: raw `new`/`delete` ownership is manual; C API behavior here is ABI-sensitive and broadly used by bindings.
- Study notes: this is target-agnostic infrastructure, not per-architecture logic.
