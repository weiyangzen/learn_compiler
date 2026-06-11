# Research: sources/lttng-tools/src/common/urcu.hpp

Source group: `group-007337-129ebbba69c0`
Grouped report: `Docs/researches/groups/group-007337-129ebbba69c0_research.md`

## `sources/lttng-tools/src/common/urcu.hpp`
- Purpose: C++ RAII and iteration adapters over liburcu reader locks, lock-free hash tables, and RCU/list traversal.
- Important symbols: `details::read_lock`, `read_lock_guard`, `unique_read_lock`, `lfht_iteration_adapter`, `lfht_filtered_iteration_adapter`, `list_iteration_adapter`, `rcu_list_iteration_adapter`, `scoped_thread_registration`, `scoped_rcu_read_lock`, `is_list_empty()`.
- Dependencies: liburcu headers, common exception/assert/container helpers, standard mutex/iterator/type traits.
- Integration role: makes liburcu primitives usable with safer C++ idioms, especially ranged-for iteration while automatically holding read locks.
- Risks: iterators rely on underlying container lifetime and RCU rules; dereferencing end iterators throws; use of `std::iterator` is legacy and may warn on newer toolchains; `scoped_thread_registration` destructor always unregisters, so manual `unregister_thread()` must not be followed by another destructor-triggered unregister on a still-armed object.
- Study notes: `get_element_from_node()` abstracts both raw `cds_lfht_node` members and `lttng_ht_node`-derived members, which is the key bridge between LTTng’s wrappers and liburcu internals.
