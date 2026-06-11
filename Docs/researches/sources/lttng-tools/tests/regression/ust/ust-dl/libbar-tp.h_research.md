# Research: sources/lttng-tools/tests/regression/ust/ust-dl/libbar-tp.h

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-dl/libbar-tp.h`
Purpose: declares provider `libbar` with a single empty-payload `bar` event. It provides the tracepoint ABI consumed by `libbar.c`.
Study notes: the provider name and include path are the important configuration. Risk is low; its value is in dynamic library load/unload coverage rather than payload semantics.
