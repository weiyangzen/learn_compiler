# Research: sources/perfetto/include/perfetto/tracing/core/trace_config.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing/core/trace_config.h`
Wrapper over generated `trace_config.gen.h` plus helper `GetTriggerMode`. Important behavior is that `GetTriggerMode` overrides the proto’s `trigger_mode()` with `CLONE_SNAPSHOT` if `use_clone_snapshot_if_available()` is set, preserving legacy semantics. Dependencies are `forward_decls.h` and the generated trace-config proto. Risk/study note: the helper bakes policy on top of raw proto fields, so callers using it may observe different semantics than direct proto access.
