# Research: sources/mold/third-party/tbb/src/tbb/pm_client.h

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/pm_client.h`
- Purpose: base class for market/permit-manager clients, wrapping an `arena` and its worker demand.
- Important symbols: `pm_client`, `priority_level`, `set_top_priority`, `update_request`, `register_thread`, `unregister_thread`.
- Dependencies: `arena.h`.
- Integration role: adapter between permit-management logic and arena-specific request/allotment behavior.
- Risks: cached `my_min_workers`/`my_max_workers` must stay in sync with `arena::update_request`; only derived classes perform actual thread registration hooks.
