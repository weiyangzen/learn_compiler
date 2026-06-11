# Research: sources/lttng-modules/include/instrumentation/events/ext4.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/ext4.h`
- Purpose: Large tracepoint surface for ext4 inode lifecycle, write paths, delayed allocation, mballoc, extent mapping/removal, journal starts, cache/extents, and fast-commit replay.
- Important symbols/configuration: Local helpers `EXT4_I(inode)` and `TP_MODE_T`; many event classes such as `ext4__write_begin`, `ext4__write_end`, `ext4__folio_op`/`ext4__page_op`, `ext4__mballoc`, `ext4__map_blocks_enter/exit`, `ext4__es_extent`, with many kernel-version branches for field and prototype changes.
- Dependencies/integration: Tied directly to ext4 private structs like `ext4_allocation_context`, `ext4_prealloc_space`, `ext4_map_blocks`, `ext4_extent`, and journaling-related fields; this header acts as a compatibility shim over evolving upstream ext4 tracepoint ABIs.
- Risks/study notes: High maintenance risk from struct churn and field removals such as folio/page transitions, reservation accounting changes, journal start argument changes, and partial-cluster representation changes; when studying behavior, group events by subsystem rather than reading top-to-bottom.
