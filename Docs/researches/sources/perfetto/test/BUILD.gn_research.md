# Research: sources/perfetto/test/BUILD.gn

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/test/BUILD.gn`
Main test/build manifest for Perfetto integration tests, fuzzers, helpers, examples, and benchmarks. Important configuration gates are `enable_perfetto_integration_tests`, `enable_perfetto_benchmarks`, `enable_perfetto_traced_probes`, Android/Chromium conditionals, and `data_deps` on built tools; this file shows how tracing test utilities are composed and where platform-specific coverage lives.
