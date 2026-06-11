# Research: sources/lttng-tools/tests/regression/ust/ust-dl/libfoo-tp.h

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-dl/libfoo-tp.h`
Purpose: declares provider `libfoo` with one empty `foo` event. It is the metadata side of `libfoo.c`.
Study notes: simplest possible event shape, chosen so the dl test focuses on load/unload instrumentation rather than payload decoding. Risk is minimal.
