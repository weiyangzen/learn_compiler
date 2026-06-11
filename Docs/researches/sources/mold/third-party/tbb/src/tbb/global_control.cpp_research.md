# Research: sources/mold/third-party/tbb/src/tbb/global_control.cpp

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/global_control.cpp`
- Purpose: implements process-wide `global_control` state, including active parallelism, stack size, terminate-on-exception, and scheduler-handle lifetime management.
- Important symbols: `control_storage` hierarchy, `allowed_parallelism_control`, `stack_size_control`, `terminate_on_exception_control`, `lifetime_control`, exported `create`, `destroy`, `global_control_active_value`.
- Dependencies: public `global_control.h`, allocators, `spin_mutex`, `governor.h`, `threading_control.h`, `market.h`, `misc.h`.
- Integration role: bridges user-facing `oneapi::tbb::global_control` objects to runtime knobs, especially `threading_control::set_active_num_workers`.
- Behavior: controls are stored as ordered `std::set`s of active control objects; per-parameter preference rules decide the active value (`min` for allowed parallelism, mostly `max` otherwise).
- Risks: global raw-pointer array `controls[]` requires strict initialization/teardown ordering; `global_control_lock/unlock` manually lock all control mutexes, so lock ordering must remain consistent.
