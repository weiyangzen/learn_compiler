# Research: sources/mold/third-party/tbb/src/tbb/queuing_rw_mutex.cpp

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/queuing_rw_mutex.cpp`
- Purpose: queue-based reader/writer mutex implementation with fair handoff, reader chaining, upgrade/downgrade support, and detailed memory-order control.
- Important symbols/config: `tricky_atomic_pointer` packs low-bit flags into `scoped_lock*`; `state_t_flags` encodes writer/reader/upgrade states; `queuing_rw_mutex_impl::{acquire,try_acquire,release,upgrade_to_writer,downgrade_to_reader}` implement the algorithm; internal per-node lock uses `my_internal_lock` with `RELEASED/ACQUIRED`.
- Dependencies/integration/risk: depends on `oneapi/tbb/queuing_rw_mutex.h`, `_assert.h`, `_utils.h`, and ITT hooks. This is a core synchronization primitive used via exported C++ ABI wrappers at file end. Major risk is algorithm fragility: comments warn structure matters and changes should be modeled with SPIN; correctness depends on pointer tagging, release sequences, and carefully placed acquire/release/seq_cst operations. Good study targets are writer release, reader unlinking, and upgrade waiter transitions.
