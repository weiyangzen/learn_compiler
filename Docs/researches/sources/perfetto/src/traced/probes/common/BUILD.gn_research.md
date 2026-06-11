# Research: sources/perfetto/src/traced/probes/common/BUILD.gn

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/common/BUILD.gn`
Defines the `common` probe helper source set and splits unit-test support from production code. `android_cpu_per_uid_poller` and `cpu_freq_info` live here; tests pull `:test_support`, gtest/gmock, and tracing test utilities. Integration note: `android_cpu_per_uid_poller` depends on `android_internal:lazy_library_loader`, so this target carries Android-internal dynamic loading concerns into consumers.
