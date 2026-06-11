# Research: sources/perfetto/src/trace_processor/importers/proto/vulkan_memory_tracker.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/vulkan_memory_tracker.h`
Purpose: declares helpers for Vulkan memory-event string handling plus interned-string lookup from packet-sequence state. The templated `GetInternedString<FieldId>` resolves `InternedString` messages and interns their bytes into storage.

Dependencies: packet-sequence state, trace storage/context, Vulkan-memory-event and profiling protos. Study note: enum-string lookup is local, while arbitrary per-sequence strings still come from protobuf intern tables.
