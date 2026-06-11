# Research: sources/lttng-tools/src/lib/lttng-ctl/lttng-ctl.cpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/lttng-ctl.cpp`
- Purpose: main liblttng-ctl implementation: sessiond connection management, RPC transport, session/channel/event/session/trigger APIs, and many legacy wrappers.
- Key symbols: global connection state (`sessiond_socket`, `sessiond_sock_path`, `connected`, `tracing_group`); transport helpers `send_session_msg/varlen/fds`, `recv_*`, `lttng_ctl_ask_sessiond_*`; session lifecycle (`lttng_create_session*`, `_lttng_stop_tracing`, `lttng_destroy_session*`); event/channel ops (`lttng_enable_event_with_exclusions`, `lttng_disable_event_ext`, `lttng_enable_channel`, list APIs); trigger/error-query APIs; numerous channel-attribute getters/setters.
- Dependencies/integration: central glue to `sessiond-comm`, payload/buffer types, filter parser/bytecode generation, event-rule conversion, session descriptors, trigger serialization, userspace probe fd passing, and default config helpers.
- Risks/study notes: this file mixes legacy `lttng_event` serialization with newer `lttng_event_rule` serialization in one payload; `_lttng_stop_tracing()` busy-waits with `usleep`; global connection state means helper calls are not obviously thread-safe; there is duplicated `LTTNG_EVENT_ALL` handling in enable-event paths, worth tracing carefully during refactors.
