# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_config_muxer_unittest.cc

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_config_muxer_unittest.cc`
A large test suite covering buffer-size computation, atrace/category merging, compact-sched enablement, syscall filter muxing, event enable/disable flows, wildcard/group expansion, generic-event suppression, funcgraph setup, exclusive-feature gating, tracefs option validation/restoration, kprobe installation, and secondary-instance restrictions. The file builds detailed mocks for `Tracefs`, `AtraceWrapper`, and optionally `ProtoTranslationTable`, plus fake syscall/event tables. Integration role: this is the executable specification for the muxer’s concurrency and cleanup semantics, especially its interaction with tracefs file writes. Risks/study notes: many important behaviors are only obvious from tests, such as “ftrace group events are implicitly enabled,” “secondary instances reject atrace,” and “generic syscall trace with no explicit filter means all syscalls.”
