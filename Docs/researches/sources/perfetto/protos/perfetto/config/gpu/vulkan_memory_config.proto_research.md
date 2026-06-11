# Research: sources/perfetto/protos/perfetto/config/gpu/vulkan_memory_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/gpu/vulkan_memory_config.proto`
Defines `VulkanMemoryConfig` with two booleans: `track_driver_memory_usage` and `track_device_memory_usage`. Purpose is selective capture of Vulkan memory usage classes. Integration role is the config payload for Vulkan memory tracking data sources. Study note: schema is intentionally minimal and exposes only category enablement.
