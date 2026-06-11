# Research: sources/lttng-tools/src/bin/lttng-sessiond/consumer.hpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/consumer.hpp`
- Purpose: declares the consumer transport model and public sessiond-side consumer API.
- Important symbols: `consumer_socket` stores an fd pointer plus external mutex, registration flags, and hashtable node; `consumer_data` owns global consumer process state; `consumer_output` models local vs network destinations and reference-counted socket sets; `lttng::sessiond::consumer::{channel_memory_usage, stream_memory_reclamation_result_group}` define typed results for newer memory-management commands.
- Dependencies: `consumer-destination-type.hpp`, `recording-channel-configuration.hpp`, URCU refs, `lttng_uri`, consumer protocol structs from included LTTng headers, and nonstd optional.
- Integration role: exposes the stable interface used by session/orchestrator code to create/copy outputs, emit commands, manage sockets, and query memory/runtime state.
- Risks: ownership is subtle because `consumer_socket::fd_ptr` and `lock` are borrowed, not owned; `consumer_output` mixes C-style unions/bitfields with C++ refcount semantics; `max_constexpr` exists only to satisfy a C++11-era constexpr limitation.
- Study notes: use this as the map for `consumer.cpp`; note which calls require lock/RCU discipline from comments rather than type-level enforcement.
