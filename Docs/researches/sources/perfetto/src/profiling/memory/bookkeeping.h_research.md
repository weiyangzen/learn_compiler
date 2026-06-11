# Research: sources/perfetto/src/profiling/memory/bookkeeping.h

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/bookkeeping.h`
- Purpose: declares `HeapTracker`, the per-process allocation bookkeeping core used after unwinding. It tracks live allocations by address plus aggregate per-callstack accounting, sharing callstack nodes through `GlobalCallstackTrie`.
- Important symbols: `CallstackAllocations` stores a trie node plus either `retain_max` state (`max/cur/max_count/cur_count`) or cumulative totals (`allocated/freed/allocation_count/free_count`) via a tagged-by-mode union; `Allocation` increments/decrements `CallstackAllocations::allocs` on ownership changes; `pending_operations_` encodes out-of-order malloc/free sequencing.
- Dependencies: `GlobalCallstackTrie`, `Interned<Frame>` cache, `unwindstack::FrameData`, and `unwound_messages.h` types. The frame cache is keyed by absolute PC and explicitly invalidated when maps may have changed.
- Integration role: producer-side unwinding feeds `RecordMalloc`/`RecordFree`; dump code consumes `GetCallstackAllocations` and `GetAllocations`. `dump_at_max_mode_` switches semantics between cumulative traffic and “retained at peak” reporting.
- Risks: heavy reliance on manual lifecycle/refcount conventions; `CallstackAllocations` cleanup is intentionally delayed until a later dump, so zero-live callstacks can persist transiently; correctness depends on monotonic sequence-number handling across out-of-order arrivals; the union requires mode-consistent access.
- Study notes: `GetCallstackAllocations` does a two-phase GC of dead callstacks so dumps can still emit alloc/free deltas for recently emptied sites. `AddToCallstackAllocations` has an O(n) reset path when a new global max is found but not via adjacent sequence numbers.
