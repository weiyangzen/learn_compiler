# Research: sources/mold/third-party/tbb/include/oneapi/tbb/queuing_rw_mutex.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/queuing_rw_mutex.h`
Declares a fair queued reader-writer mutex interface, but defers core implementation to exported `r1` functions. Important symbols are `queuing_rw_mutex`, nested `scoped_lock`, lock state fields (`my_prev`, `my_next`, `my_state`, `my_going`, `my_internal_lock`), and exported operations `acquire`, `try_acquire`, `release`, `upgrade_to_writer`, `downgrade_to_reader`, `is_writer`. Depends on `_config.h`, mutex common helpers, profiling, and runtime implementation linkage. Integration role: stable public ABI for queued RW locking while keeping heavy logic out-of-line. Risks/study notes: header alone does not reveal state encoding; ABI coupling to runtime is critical.
