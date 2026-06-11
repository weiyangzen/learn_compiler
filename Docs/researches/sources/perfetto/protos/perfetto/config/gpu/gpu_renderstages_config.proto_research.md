# Research: sources/perfetto/protos/perfetto/config/gpu/gpu_renderstages_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/gpu/gpu_renderstages_config.proto`
Defines `GpuRenderStagesConfig` with `full_loadstore`, `low_overhead`, and repeated `trace_metrics`. Purpose is trading off render-stage granularity against GPU overhead, with `low_overhead` collapsing stages into a single workload stage. Integration role is stage-metric selection for `gpu.renderstages`. Risk is loss of detail when low-overhead mode is enabled, and `full_loadstore` becomes ineffective in that mode.
