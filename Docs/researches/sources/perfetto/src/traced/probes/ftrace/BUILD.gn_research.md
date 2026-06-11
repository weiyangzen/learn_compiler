# Research: sources/perfetto/src/traced/probes/ftrace/BUILD.gn

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/ftrace/BUILD.gn`
Defines the large ftrace probe subsystem: core `ftrace`, auxiliary `tracefs`, reusable `test_support`, generated test proto libraries, privileged integration tests, and a libFuzzer target. Dependencies show this is one of Perfetto’s densest integration points, spanning tracing core, Android internal loaders, kernel symbolization, protozero, and format parsing. Study note: Windows is excluded up front, and many tests/benchmarks are gated by build flags.
