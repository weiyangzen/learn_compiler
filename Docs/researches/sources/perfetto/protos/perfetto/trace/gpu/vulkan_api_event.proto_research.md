# Research: sources/perfetto/protos/perfetto/trace/gpu/vulkan_api_event.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/gpu/vulkan_api_event.proto`
Schema for selected Vulkan API calls. `VulkanApiEvent` is a `oneof` over `VkDebugUtilsObjectName` and `VkQueueSubmit`; the latter explicitly states that `submission_id` must match `GpuRenderStageEvent.submission_id` for correlation. Integration role is CPU-side Vulkan API tracing linked to GPU execution.
