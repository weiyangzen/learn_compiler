# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceMemoryOperations.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceMemoryOperations.cpp`
Reduces memory-operation semantics in three ways: clear volatility, relax atomic sync scopes to `System`, and relax atomic orderings toward non-atomic/monotonic. It walks instructions and edits `LoadInst`, `StoreInst`, `AtomicRMWInst`, `AtomicCmpXchgInst`, `FenceInst`, and `MemIntrinsic`. Dependencies are IR memory/atomic instruction classes. Main risk is major semantic weakening; verifier safety is mostly preserved because the pass edits within legal API ranges.
