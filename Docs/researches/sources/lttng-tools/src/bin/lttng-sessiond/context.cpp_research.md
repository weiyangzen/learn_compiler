# Research: sources/lttng-tools/src/bin/lttng-sessiond/context.cpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/context.cpp`
- Purpose: placeholder translation unit documenting removal of legacy `context_ust_add()`.
- Important symbols: none beyond the comment.
- Dependencies: none visible besides the source file itself.
- Integration role: preserves the file path/build target while signaling that context handling moved into the configuration layer.
- Risks: callers expecting old behavior must already have been migrated; this file provides no compatibility shim.
- Study notes: treat as a migration marker rather than executable logic.
