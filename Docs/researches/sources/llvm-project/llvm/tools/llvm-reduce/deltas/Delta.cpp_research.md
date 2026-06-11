# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/Delta.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/Delta.cpp`
Implements the generic delta-debugging loop used by all specialized passes. Important pieces are chunk splitting (`increaseGranularity`), candidate evaluation (`CheckChunk`), parallel bitcode-based chunk processing (`ProcessChunkFromSerializedBitcode`), and `runDeltaPass`, which counts reduction opportunities, verifies invariants, and iteratively removes uninteresting chunks. It depends on `Oracle`, `ReducerWorkItem::clone()/writeBitcode()/readBitcode()`, `TestRunner`, LLVM threading, and verifier APIs; integration-wise every delta pass supplies only a reducer callback and description. Key risks are heavy reliance on stable `Oracle::shouldKeep()` call counts, coarse-grained invalid-reduction skipping, and partial parallel short-circuiting that still waits for all queued tasks.
