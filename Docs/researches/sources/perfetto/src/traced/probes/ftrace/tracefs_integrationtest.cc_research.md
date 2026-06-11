# Research: sources/perfetto/src/traced/probes/ftrace/tracefs_integrationtest.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/tracefs_integrationtest.cc`
Purpose: end-to-end tests against a real tracefs instance, mostly disabled due to concurrency/race issues in CI and Android environments. It exercises event enablement, trace clearing, trace marker writes, clock switching, buffer sizing, state hard reset, and enabled-event enumeration.

Important coverage: `HardResetFtraceState` expectations document default buffer size/tracing/event state after reset. Study note: despite being disabled, these tests are useful documentation of intended real-kernel behavior.
