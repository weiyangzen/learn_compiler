# Research: sources/lttng-ust/src/lib/lttng-ust.pc.in

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust.pc.in`
Pkg-config template for consumers of the UST userspace tracer. It exposes the install prefix, include path, and required libs `-llttng-ust -llttng-ust-common -ldl`; study note: `Requires:` is empty, so transitive dependencies are mostly encoded in `Libs`.
