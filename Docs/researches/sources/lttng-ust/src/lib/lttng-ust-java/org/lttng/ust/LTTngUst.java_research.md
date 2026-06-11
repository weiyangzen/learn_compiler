# Research: sources/lttng-ust/src/lib/lttng-ust-java/org/lttng/ust/LTTngUst.java

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-java/org/lttng/ust/LTTngUst.java`
Public Java API for generic UST tracepoints. It exposes `init()` plus five native methods and documents the schema limitation imposed by the C tracepoint declarations; risk/study note: callers must explicitly `init()` before using any native method.
