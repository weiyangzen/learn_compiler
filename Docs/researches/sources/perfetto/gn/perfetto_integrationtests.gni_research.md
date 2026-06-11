# Research: sources/perfetto/gn/perfetto_integrationtests.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/perfetto_integrationtests.gni`
Build manifest for integration test targets, expanded conditionally based on IPC, system consumer, traced_probes, heapprofd, trace processor, and traced_relay availability. It encodes environment assumptions, such as some tests only existing in standalone non-Android builds because of test data availability. Study note: this file is the high-level truth for which integration suites exist in a given configuration.
