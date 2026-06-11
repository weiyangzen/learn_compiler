# Research: sources/perfetto/protos/perfetto/trace/linux/BUILD.gn

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/linux/BUILD.gn`
GN build file for Linux-specific trace protos. It packages just `journald_event.proto` into a `perfetto_proto_library("@TYPE@")`. The separation from `ftrace`/`generic_kernel` packages suggests a new Linux userspace data-source family.
