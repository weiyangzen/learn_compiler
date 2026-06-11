# Research: sources/mold/third-party/tbb/src/tbb/observer_proxy.cpp

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/observer_proxy.cpp`
- Purpose: implementation of task-scheduler observer registration, lifetime management, and callback delivery.
- Important symbols: `observer_proxy`, `observer_list::{clear, insert, remove, remove_ref, do_notify_entry_observers, do_notify_exit_observers}`, exported `observe`.
- Dependencies: `observer_proxy.h`, `arena.h`, `main.h`, `thread_data.h`, atomics.
- Integration role: decouples observer object lifetime from scheduler traversal by wrapping observers in reference-counted proxies attached to arena-local lists.
- Concurrency model: list operations use `spin_rw_mutex`; callback delivery increments both proxy refs and observer busy counts, then releases locks before calling user code.
- Risks: lifetime protocol is intricate; `observe(false)` spins until `my_busy_count` reaches zero; comments acknowledge races with list cleanup and arena destruction that are handled manually.
