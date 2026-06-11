# Research: sources/lttng-tools/src/bin/lttng-sessiond/consumer.cpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/consumer.cpp`
- Purpose: implements the sessiond-side transport/control layer for consumer daemons: socket lifecycle, message marshalling, fd passing, trace-chunk operations, metadata/channel commands, relayd hookup, and newer bulk memory-usage/reclamation requests.
- Important symbols: `consumer_request()` is the C++ exception-throwing request/reply helper; `consumer_socket_send/recv()` invalidate dead fds on I/O failure; `consumer_init_*_comm_msg()` populate ABI structs; `consumer_create_trace_chunk()` / `consumer_close_trace_chunk()` / `consumer_trace_chunk_exists()` drive trace-chunk protocol; `lsc::get_channels_memory_usage()` and `lsc::reclaim_channels_memory()` parse packed reply payloads with `binary_view`.
- Dependencies: heavy coupling to `lttcomm_consumer_msg` protocol structs, `lttng_trace_chunk`, relayd APIs, URCU hash/list iteration, global sessiond consumer fds/locks, and `health_code_update()` heartbeat instrumentation.
- Integration role: this is the boundary between high-level session/orchestrator logic and the consumer daemon ABI; most domain runtime operations eventually translate into one of these commands.
- Risks: many functions require caller-held socket locks or RCU read locks and only assert that discipline; protocol parsing assumes reply ordering/grouping by channel key; `consumer_copy_sockets()` reuses `fd_ptr` and lock pointers across outputs, so lifetime assumptions are non-local; network URI path sanitization only blocks `"../"` substring, not broader normalization issues.
- Study notes: read alongside the consumer protocol struct definitions and caller sites in UST/kernel orchestrators; the newer vector-returning APIs are the clearest examples of the modern C++ wrapper style layered over legacy C transport.
