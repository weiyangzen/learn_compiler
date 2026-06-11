# Research: sources/perfetto/src/traced/probes/sys_stats/BUILD.gn

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/sys_stats/BUILD.gn`
GN target for `linux.sys_stats` plus its tests. It binds tracing core, sys-stats counter extensions, config/common/trace protobufs, base, and common helpers, while the test target adds generated C++ protos and tracing test support. Integration role is standard build exposure; study note: this probe has the broadest file/proto surface in the subset.
