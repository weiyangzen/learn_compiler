# Research: sources/perfetto/src/traceconv/trace_to_bundle.h

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/trace_to_bundle.h`
- Purpose: defines the bundle API and the configuration boundary for symbol paths, ProGuard maps, auto-discovery toggles, verbosity, and environment-derived directories.
- Study notes: `BundleContext` is the contract consumed by CLI `bundle` mode; `ProguardMapSpec` supports optional package scoping, which the integration tests exercise.
