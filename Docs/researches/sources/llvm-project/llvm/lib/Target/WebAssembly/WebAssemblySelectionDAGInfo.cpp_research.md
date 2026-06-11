# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySelectionDAGInfo.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySelectionDAGInfo.cpp`
- Purpose: target `SelectionDAG` hook implementation, mainly specializing bulk-memory lowering for memcpy/memmove/memset.
- Important symbols/config: target nodes `WebAssemblyISD::CALL` / `RET_CALL`; `EmitTargetCodeForMemcpy`, `EmitTargetCodeForMemmove`, `EmitTargetCodeForMemset`.
- Dependencies/integration: consults `WebAssemblySubtarget::hasBulkMemoryOpt()` and address-width to decide whether to emit target-specific DAG nodes using memory index `0` and `i32`/`i64` lengths.
- Behavior notes: uses custom `MEMCPY`/`MEMSET` target nodes instead of raw Wasm `memory.copy` / `memory.fill` because LLVM IR expects zero-length operations not to trap on invalid pointers.
- Risks/study notes: the zero-length semantic adjustment is the key subtlety here. If bulk-memory support is absent, the hooks return empty `SDValue` and generic lowering must handle the intrinsic.
