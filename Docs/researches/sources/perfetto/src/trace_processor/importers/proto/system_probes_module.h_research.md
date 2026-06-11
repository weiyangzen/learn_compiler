# Research: sources/perfetto/src/trace_processor/importers/proto/system_probes_module.h

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/system_probes_module.h`
Header for the system-probes module, mostly exposing the standard module hooks and owning a `SystemProbesParser`. There is no extra policy in this file beyond field registration and dispatch structure. Study note: real semantics live in the parser; this module only establishes when those semantics run.
