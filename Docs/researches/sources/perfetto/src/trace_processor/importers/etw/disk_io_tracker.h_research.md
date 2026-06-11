# Research: sources/perfetto/src/trace_processor/importers/etw/disk_io_tracker.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etw/disk_io_tracker.h`
Purpose: declaration of the ETW disk-I/O tracker and its pre-interned argument-name strings. Public API is a single `ParseDiskIo`.
Integration: lightweight helper owned by `EtwParser`. Study note: constructor-side string interning is the only visible optimization, but it matters because these parsers run per event.
