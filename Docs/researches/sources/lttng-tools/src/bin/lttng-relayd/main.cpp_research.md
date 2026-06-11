# Research: sources/lttng-tools/src/bin/lttng-relayd/main.cpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/main.cpp`
- Purpose: primary relay daemon entrypoint and protocol engine. It parses config/env/CLI, initializes global registries and threads, accepts control/data sockets, and dispatches relay protocol commands for sessions, streams, indexes, trace chunks, and viewer/live integration.
- Important symbols/config:
  - Global options: `opt_output_path`, `opt_working_directory`, `opt_pid_file`, `opt_group_output_by`, `opt_allow_clear`, `opt_dynamic_port_allocation`, `lttng_opt_fd_pool_size`.
  - Global registries: `relay_streams_ht`, `viewer_streams_ht`, `sessions_ht`, `viewer_sessions_ht`, `sessiond_trace_chunk_registry`, `the_fd_tracker`, `health_relayd`.
  - Thread state: `listener_thread`, `dispatcher_thread`, `worker_thread`, `health_thread`, `relay_conn_queue`, `relay_conn_pipe`, `dispatch_thread_exit`, `lttng_relay_ready`.
  - CLI/config handling centers on `long_options`, `set_option()`, `config_entry_handler()`, `set_options()`, and `set_fd_pool_size()`.
- Dependencies:
  - Internal relay modules: `connection`, `session`, `stream`, `ctf-trace`, `index`, `live`, `viewer-session`, `viewer-stream`, `sessiond-trace-chunks`, `tcp_keep_alive`, `tracefile-array`, `utils`.
  - Common infra: URI/socket abstractions, fd tracker, health, systemd notify, dynamic buffers, config parser, URCU, futex queueing, trace chunk/sessiond comm ABIs.
- Integration role:
  - `relay_thread_listener()` owns listening sockets, creates `relay_connection` objects, and feeds the dispatcher queue.
  - `relay_thread_dispatcher()` bridges accepted connections to the worker thread via `relay_conn_pipe`.
  - `relay_thread_worker()` multiplexes control and data connections; control is deliberately prioritized over data.
  - Control command handlers (`relay_create_session`, `relay_add_stream`, `relay_recv_index`, `relay_create_trace_chunk`, `relay_close_trace_chunk`, etc.) are the protocol boundary between producer daemons and storage/viewer state.
- Risks:
  - Heavy use of globals and cross-thread ownership makes lifetime bugs easy, especially around session/stream abort, RCU teardown, and trace chunk transitions.
  - Protocol compatibility logic is version-fragmented (`2.1`, `2.4`, `2.11`, `2.15+`) and sensitive to struct packing/endian correctness.
  - `publish_connection_local_streams()` manually unlocks `session->lock` after an RAII guard is created; that pattern is worth auditing closely.
  - Error paths often stop all threads; localized failures can escalate to daemon-wide shutdown.
- Study notes:
  - Start from `main()`, then `relay_thread_listener()`, `relay_thread_dispatcher()`, `relay_thread_worker()`.
  - For protocol understanding, follow `relay_process_control_command()` and the control/data state machines (`relay_process_control_receive_*`, `relay_process_data_receive_*`).
  - Trace chunk rotation flow is split across create/rotate/close handlers here and stream/session helpers elsewhere.
