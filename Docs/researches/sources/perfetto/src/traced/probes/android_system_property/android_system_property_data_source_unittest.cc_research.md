# Research: sources/perfetto/src/traced/probes/android_system_property/android_system_property_data_source_unittest.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/android_system_property/android_system_property_data_source_unittest.cc`
Tests constructor filtering and single-shot emission via a mockable subclass overriding `ReadProperty()`, backed by `TraceWriterForTesting` and generated proto decoders. `Success`, `NotPermitted`, and `Failure` verify allowed-prefix filtering and omission of unreadable properties; `poll_ms` behavior is explicitly untested (`TODO`). Risk coverage gap: no assertions around delayed task scheduling, poll alignment, repeated writes, or flush timing.
