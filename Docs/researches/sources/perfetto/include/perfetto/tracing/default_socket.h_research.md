# Research: sources/perfetto/include/perfetto/tracing/default_socket.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing/default_socket.h`
Declares helpers returning default tracing IPC socket names and tokenizing producer socket lists. Important APIs are `GetConsumerSocket`, `TokenizeProducerSockets`, `GetProducerSocket`, and optional `GetRelaySocket`. It depends only on standard string/vector and `base/export.h`; integration role is environment/platform-dependent connection setup for tracing backends. Study note: behavior is implementation-defined elsewhere, so only API shape is visible here.
