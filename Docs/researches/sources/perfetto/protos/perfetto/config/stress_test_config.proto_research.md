# Research: sources/perfetto/protos/perfetto/config/stress_test_config.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/stress_test_config.proto`
Schema for stress-test configs, anchored by `StressTestConfig.trace_config` plus shared-memory sizing, producer/thread counts, event limits, nesting depth, and timing distributions. It imports the full `TraceConfig`, so this is effectively a harness config layered on top of real tracing config. Study focus should be the nested `WriterTiming` model and how burst/steady-state timing can stress patching, throughput, and buffer behavior.
