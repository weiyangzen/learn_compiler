# Research: sources/lttng-tools/src/lib/lttng-ctl/reclaim.cpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/reclaim.cpp`
- Purpose: client API for channel memory reclamation, including immediate result reporting plus asynchronous completion waiting over a persistent sessiond socket.
- Key symbols: `lttng_reclaim_handle` stores initial `lttng_reclaim_channel_memory_return`, RAII `stream_descriptor`, and optional async status; `lttng_reclaim_channel_memory()` sends `RECLAIM_CHANNEL_MEMORY`, validates returned payload size, and leaves socket open in the handle; `lttng_reclaim_handle_wait_for_completion()` uses `lttng::poller` to wait for `lttng_reclaim_channel_memory_async_completion`.
- Dependencies/integration: uses `connect_sessiond()`, raw `lttcomm_*` I/O, `common/poller.hpp`, `stream_descriptor`, reclaim-specific internal/public headers, and optional status caching.
- Risks/study notes: newer API style than older handle files: C++ RAII, exceptions, no manual state machine; async protocol assumes a fixed completion struct rather than generic `lttcomm_lttng_msg`, so wire compatibility is strict.
