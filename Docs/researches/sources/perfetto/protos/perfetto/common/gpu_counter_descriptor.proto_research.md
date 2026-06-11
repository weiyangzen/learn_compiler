# Research: sources/perfetto/protos/perfetto/common/gpu_counter_descriptor.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/gpu_counter_descriptor.proto`
- Purpose: rich descriptor schema for GPU counters, groups, units, blocks, and sampling capabilities.
- Important symbols: `GpuCounterSpec` with `peak_value` oneof, units arrays, default-selection flag, fixed `GpuCounterGroup` enum, `ValueDirection`, `GpuCounterBlock`, custom `GpuCounterGroupSpec`, `MeasureUnit`.
- Integration role: lets producers describe counters in a way trace processor/UI can group, label, scale, and plot correctly.
- Risks: `value_direction` changes how samples are drawn over time; custom `group_id` can also override fixed-group display metadata; numeric ids for counters/groups/blocks must remain coherent across emitted samples.
- Study notes: this proto is both schema and rendering contract for the UI.
