# Research: sources/perfetto/include/perfetto/protozero/message.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/protozero/message.h`
Core append-only protozero message writer. It manages nested-message lifetimes over `ScatteredStreamWriter` and `MessageArena`, supports varint/fixed/string/bytes append operations, and finalization backfills size fields with optional compaction. This is a central runtime piece; risks are strict POD-only subclass requirements, implicit finalization of child messages when parent appends something else, and debug-only stale-handle checks.
