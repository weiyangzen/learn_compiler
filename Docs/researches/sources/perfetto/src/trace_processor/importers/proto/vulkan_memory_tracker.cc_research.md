# Research: sources/perfetto/src/trace_processor/importers/proto/vulkan_memory_tracker.cc

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/vulkan_memory_tracker.cc`
Purpose: preinterns human-readable enum strings for Vulkan memory events. Constructor fills three `std::vector<StringId>` tables for source, operation, and allocation scope.

Important symbols: `FindSourceString`, `FindOperationString`, and `FindAllocationScopeString` are array lookups by enum ordinal. Risk/study note: correctness assumes protobuf enum ordinals stay aligned with the hardcoded arrays.
