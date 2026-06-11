# Research: sources/mold/third-party/tbb/src/tbb/address_waiter.cpp

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/src/tbb/address_waiter.cpp`
- Purpose: hashed wait/notify table for parking threads on arbitrary memory addresses.
- Important symbols/configuration: `address_context`, `address_waiter`, fixed `address_waiter_table[2048]`, `wait_on_address`, `notify_by_address`, `notify_by_address_one`, `notify_by_address_all`.
- Dependencies/integration role: built on `concurrent_monitor_base` and used as an address-based synchronization primitive inside TBB internals.
- Risks/study notes: table size is heuristic, so unrelated addresses can collide and share monitors; cleanup requires `clear_address_waiter_table()`.
