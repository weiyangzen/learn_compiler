# Research: sources/mold/third-party/tbb/src/tbb/market.cpp

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/market.cpp`
- Purpose: implements the default permit manager that distributes worker allotments across arenas.
- Important symbols: `market`, `tbb_permit_manager_client`, `register_client`, `unregister_and_destroy_client`, `update_allotment`, `adjust_demand`, `set_active_num_workers`.
- Dependencies: `arena.h`, `market.h`, `cache_aligned_allocate`.
- Integration role: central policy engine mapping total worker budget and per-arena demand/priority into per-arena `set_allotment()` values.
- Behavior: priorities are processed in order, but clients within a priority are served in reverse insertion order; soft limit `0` still grants one worker if mandatory work exists.
- Risks: fairness is policy-driven rather than strict; allotment math uses carried remainder and demand snapshots under one lock, so behavior is deterministic but not obviously intuitive.
