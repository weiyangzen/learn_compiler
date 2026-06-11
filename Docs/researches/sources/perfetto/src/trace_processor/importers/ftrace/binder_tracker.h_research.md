# Research: sources/perfetto/src/trace_processor/importers/ftrace/binder_tracker.h

Source group: `group-007506-47b39bdd4529`
Grouped report: `Docs/researches/groups/group-007506-47b39bdd4529_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/binder_tracker.h`
- Purpose: public declaration of the Binder tracker API and its retained state.
- Important symbols:
  - Public Binder protocol constants: `kBC_*` userspace-to-kernel commands and `kBR_*` kernel-to-userspace returns.
  - `GetOrCreate(TraceProcessorContext*)`: singleton-style context attachment via `context->binder_tracker`.
  - Main API mirrors parsed ftrace events: `Transaction`, `TransactionReceived`, `CommandToKernel`, `ReturnFromKernel`, lock events, and `TransactionAllocBuf`.
  - `OutstandingTransaction`: stores transaction type, arg callback, sender track/slice IDs for later receive-side completion/flow linking.
  - `TxnFrame` and `TxnInfo`: thread-local stack frame state for nested synchronous Binder activity.
  - `utid_stacks_empty()`: test-only invariant check.
- Dependencies:
  - `ArgsTracker`, `TraceStorage`, `TraceProcessorContext`, `Destructible`, `FlatHashMap`, STL `stack`, `optional`, `unordered_map`.
- Integration role: sits inside `TraceProcessorContext` as a reusable importer component; uses thread IDs from ftrace and translates them into Perfetto `UniqueTid`/track abstractions.
- Risks:
  - The comment explicitly avoids `FlatHashMap` for `outstanding_transactions_` due to perf problems on insert/erase-heavy workloads, indicating this path is hot.
  - Raw command values are ABI-sensitive constants; any kernel-side evolution requires maintenance.
  - Pointer-returning helpers (`GetTidTopFrame`, `PushTidFrame`) note invalidation hazards.
- Study notes:
  - API naming uses `tid`/`pid` inconsistently in signatures; implementation resolves via `GetOrCreateThread`, so reader should check actual event semantics rather than names alone.
  - String IDs cached as const members define the slice/arg schema emitted by the tracker.
