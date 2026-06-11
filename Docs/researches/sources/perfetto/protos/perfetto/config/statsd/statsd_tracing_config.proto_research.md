# Research: sources/perfetto/protos/perfetto/config/statsd/statsd_tracing_config.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/statsd/statsd_tracing_config.proto`
Defines `StatsdTracingConfig` and `StatsdPullAtomConfig`, importing `atom_ids.proto` to let configs use typed `AtomId` enums with `raw_*` escape hatches. Purpose is selecting push atoms and configuring periodic pull atoms, including package scoping and pull frequency. Key risk is dual representation: callers must avoid duplicate/overlapping enum and raw IDs, and consumers must handle unknown/non-AOSP atoms correctly.
