# Research: sources/perfetto/protos/perfetto/config/gpu/gpu_counter_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/gpu/gpu_counter_config.proto`
Defines `GpuCounterConfig` for GPU counter tracing. Key fields are sampling period, `counter_ids` vs `counter_names`, `fix_gpu_clock`, and the `instrumented_sampling_mode` oneof, especially `InstrumentedSamplingConfig` with `ActivityNameFilter`, TX-range include/exclude globs, and `ActivityRange` skip/count windows. Integration role is both normal counter polling and more selective command-buffer instrumentation based on activity identity/context. Risks are configuration complexity and producer capability dependencies; comments explicitly note name/glob support is descriptor-dependent and `counter_ids`/`counter_names` should not both be used.
