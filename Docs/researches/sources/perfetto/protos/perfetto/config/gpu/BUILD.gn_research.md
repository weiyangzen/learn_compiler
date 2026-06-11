# Research: sources/perfetto/protos/perfetto/config/gpu/BUILD.gn

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/gpu/BUILD.gn`
GN proto-library target for GPU-related configs. It groups `gpu_counter_config.proto`, `gpu_renderstages_config.proto`, and `vulkan_memory_config.proto`. Integration role is build-time packaging of GPU tracing config schemas. Study note: no extra deps are declared here, so these protos appear self-contained in this subset.
