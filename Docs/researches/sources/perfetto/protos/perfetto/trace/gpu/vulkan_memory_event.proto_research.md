# Research: sources/perfetto/protos/perfetto/trace/gpu/vulkan_memory_event.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/gpu/vulkan_memory_event.proto`
Schema for Vulkan memory allocation/bind/free activity plus typed annotations. Key symbols are `VulkanMemoryEventAnnotation` and `VulkanMemoryEvent` with `Source`, `Operation`, and `AllocationScope` enums, interned caller/annotation strings, and low-sampling device-memory fields. Study note: comments define this as a compact core event with extensible annotations, which is important for not overfitting fixed fields.
