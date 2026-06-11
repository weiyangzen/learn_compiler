# Research: sources/perfetto/protos/perfetto/config/ftrace/ftrace_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/ftrace/ftrace_config.proto`
Large, high-value schema `FtraceConfig` controlling Linux/Android kernel tracing. Important areas are event selection (`ftrace_events`, `atrace_*`, `syscall_events`, `kprobe_events`), buffering/drain behavior (`buffer_size_kb`, `buffer_size_lower_bound`, `drain_period_ms`, `drain_buffer_percent`), encoding/features (`compact_sched`, `print_filter`, `symbolize_ksyms`, `denser_generic_event_encoding`, `disable_generic_events`), advanced tracing (`enable_function_graph`, filters/roots/max depth, `instance_name`, `use_monotonic_raw_clock`, `preserve_ftrace_buffer`), and exclusive single-tenant controls (`tids_to_trace`, `tracefs_options`, `tracing_cpumask`). Integration role is the primary ABI for traced_probes/kernel tracefs setup, with many versioned comments documenting behavioral changes and platform restrictions. Risks are substantial: concurrency restrictions, debuggable-build-only features, kernel-version dependencies, high event bandwidth, and backward-compatibility complexity due to many feature gates and reserved/deprecated fields.
