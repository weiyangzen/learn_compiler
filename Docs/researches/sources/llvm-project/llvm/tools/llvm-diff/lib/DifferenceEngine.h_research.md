# Research: sources/llvm-project/llvm/tools/llvm-diff/lib/DifferenceEngine.h

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-diff/lib/DifferenceEngine.h`
Declares `DifferenceEngine`, its `Context` RAII helper, and the `Oracle` interface for custom global-value equivalence. Important methods are `diff(Module*)`, `diff(Function*)`, `log`/`logf`, `getConsumer`, `setGlobalValueOracle`, and `equivalentAsOperands(GlobalValue*)`. Dependencies are the consumer/log headers and IR forward declarations; integration role is the public API surface consumed by the CLI and potentially by tests. Study note: global-value comparison is intentionally overridable, but all other semantics are internal to the `.cpp`.
