# Research: sources/perfetto/test/stress_test/BUILD.gn

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/stress_test/BUILD.gn`
- Purpose: defines the stress-test runner and producer binaries.
- Important configuration: `executable("stress_test")` depends on generated embedded configs, `perfetto` CLI, `traced`, client APIs, regex/base support; `executable("stress_producer")` is the standalone producer workload process.
- Dependencies/integration: `data_deps` ensure `perfetto` and `traced` binaries are available at runtime; `configs` action generates the header consumed by `stress_test.cc`.
- Risks/study notes: runtime assumes sibling executables exist in the output dir; that coupling is deliberate and visible in `stress_test.cc`.
