# Research: sources/lttng-tools/src/bin/lttng-relayd/lttng-relayd.hpp

Source group: `group-007314-291b65429b16`
Grouped report: `Docs/researches/groups/group-007314-291b65429b16_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/lttng-relayd.hpp`
- Purpose: central relayd-wide declarations for shared globals, queue primitives, output-grouping configuration, and thread-control helpers.
- Important symbols: global hash tables `sessions_ht`, `relay_streams_ht`, `viewer_sessions_ht`, `viewer_streams_ht`; `sessiond_trace_chunk_registry`; CLI/config globals like `opt_output_path`, `tracing_group_name`, `config_section_name`, `opt_group_output_by`; FD tracker `the_fd_tracker`; `relay_conn_queue`.
- Dependencies/integration: used as the glue header across relayd source files; provides readiness/shutdown hooks and the thread-quit-pipe/poll-set helpers that multiple threads depend on.
- Risks/study notes: heavy global-state coupling means many subsystems coordinate through shared mutable objects rather than narrow interfaces; review of initialization order and ownership would require the implementation files not shown here.
