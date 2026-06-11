# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_concurrent_queue_base.h

Source group: `group-007400-501654c55fd9`
Grouped report: `Docs/researches/groups/group-007400-501654c55fd9_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_concurrent_queue_base.h`
- Purpose: internal implementation of concurrent queue storage, page management, tickets, and iteration.
- Important symbols: `micro_queue<T, Allocator>` is the per-lane queue with `padded_page`, `push`, `pop`, `assign`, `clear`, and invalidation logic. `concurrent_queue_rep<T, Allocator>` stripes traffic across `n_queue = 8` micro-queues using `index(k) = k * phi % n_queue`. `micro_queue_pop_finalizer` finalizes pop progress and page reclamation. `concurrent_queue_iterator_base` and `concurrent_queue_iterator` traverse a stable snapshot-like page chain.
- Storage/concurrency model: ticket counters (`head_counter`, `tail_counter`) order operations; each page holds `items_per_page` elements and a bitmask indicating constructed entries. Push allocates pages lazily and advances `tail_counter`; pop waits for `head_counter` then checks mask presence. Invalid pages are represented by pointer value `1`.
- Exception handling: failed page allocation increments `n_invalid_entries` and invalidates the page stream. Push construction uses RAII rollback to mark invalid entries and advance counters correctly.
- Dependencies: `_utils.h`, `_exception.h`, `_machine.h`, `_allocator_traits.h`, `profiling.h`, `spin_mutex.h`, `cache_aligned_allocator.h`, `<atomic>`.
- Integration role: low-level engine behind higher-level concurrent queue containers, balancing throughput with page-local locking instead of fully lock-free per-item algorithms.
- Risks: sentinel pointer `reinterpret_cast<padded_page*>(1)` is a non-portable but deliberate internal convention. Correctness depends on ticket arithmetic, `n_invalid_entries`, and strong assumptions that source queues are not concurrently modified during `assign`.
- Study notes: focus on `prepare_page`, `push`, `pop`, and `concurrent_queue_rep::empty/size`; they define observable behavior and failure semantics.
