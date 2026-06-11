# Research: sources/perfetto/src/profiling/memory/bookkeeping.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/memory/bookkeeping.cc`
- Purpose: heap allocation bookkeeping keyed by allocation address and aggregated by interned callstack.
- Important symbols: `HeapTracker::RecordMalloc`, `RecordOperation`, `CommitOperation`, and testing helpers `GetSizeForTesting`, `GetMaxForTesting`, `GetMaxCountForTesting`. It caches frames by `loc.pc`, interns callstacks through `GlobalCallstackTrie`, and uses sequence numbers to reconcile out-of-order malloc/free streams.
- Dependencies/integration: depends on `callstack_trie` interned frames/nodes and maintains per-callstack aggregate structures defined in the unseen header. Commit path distinguishes allocation commits from frees using `sequence_number` ordering and pending-op buffering.
- Risks/study notes: frame cache keyed only by program counter assumes PC uniquely determines full frame metadata in this context; if build ID or mapping details changed for the same PC, cache reuse could become stale. Sequence-number reconciliation intentionally “pretends” overwritten allocations freed at commit boundary, so temporal accuracy is traded for consistent aggregate state.
