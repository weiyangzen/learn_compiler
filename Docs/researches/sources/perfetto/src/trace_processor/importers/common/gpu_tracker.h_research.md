# Research: sources/perfetto/src/trace_processor/importers/common/gpu_tracker.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/gpu_tracker.h`
Declares a small stateful tracker around GPU identity and event-to-slice correlation. Important members are the per-machine `gpu_ids_` cache and four `FlatHashMap`s keyed by `event_id`; dependencies are `TraceStorage`, `GpuTable`, and `TraceProcessorContext`. Integration-wise this is importer infrastructure, not query logic; risk is memory growth from never-pruned maps and implicit reliance on a single current machine context. Study note: comments clearly define the semantic difference between submission, render stage, wait, and event-wait edges.
