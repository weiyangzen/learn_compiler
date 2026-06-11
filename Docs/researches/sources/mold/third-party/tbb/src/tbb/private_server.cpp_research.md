# Research: sources/mold/third-party/tbb/src/tbb/private_server.cpp

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/private_server.cpp`
- Purpose: fallback/private RML server implementation that launches and manages worker threads without an external RML server.
- Important symbols: `private_server`, `private_worker`, `wake_some`, `try_insert_in_asleep_list`, `adjust_job_count_estimate`, `make_private_server`.
- Dependencies: cache-aligned allocator, `oneapi/tbb/mutex.h`, `rml_tbb.h`, `rml_thread_monitor.h`, `scheduler_common.h`, `governor.h`, `misc.h`.
- Integration role: used when shared RML factory creation fails or private RML is selected; supplies worker lifecycle, sleeping, wakeups, and shutdown.
- Concurrency model: `my_slack` tracks spare/needed worker capacity; sleeping workers sit on `my_asleep_list_root`; wakeups may launch new threads or notify sleeping ones.
- Risks: state machine (`st_init`/`st_starting`/`st_normal`/`st_quit`) is subtle, especially around startup/shutdown races and handle ownership; wake logic intentionally separates slack accounting from sleep-list mutation.
