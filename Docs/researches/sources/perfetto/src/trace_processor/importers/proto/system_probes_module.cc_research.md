# Research: sources/perfetto/src/trace_processor/importers/proto/system_probes_module.cc

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/system_probes_module.cc`
Thin `ProtoImporterModule` adapter for system-probe packets. It routes static/system-description packets (`system_info`, `cpu_info`, `gpu_info`, `interrupt_info`) during tokenization and timestamped probe streams (`process_tree`, `process_stats`, `sys_stats`) during parse-time via `SystemProbesParser`. The integration split is the main study point: some data is safe to apply immediately, while time-series data is intentionally sorter-ordered.
