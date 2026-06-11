# Research: sources/perfetto/include/perfetto/ext/base/BUILD.gn

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/ext/base/BUILD.gn`
- Packages the larger `ext/base` header surface, conditionally adds `unix_socket.h` when IPC is enabled, optionally links Android flag C lib, and exports ASAN instrumentation config plus dependency on `../../base`.
- Integration distinguishes the lean `base` headers from richer convenience/container/platform extensions. Study note: `regex` and `version` are split into separate source sets.
