# Research: sources/perfetto/src/trace_processor/core/interpreter/BUILD.gn

Source group: `group-007499-ccaa24c4f4fe`
Grouped report: `Docs/researches/groups/group-007499-ccaa24c4f4fe_research.md`

## `sources/perfetto/src/trace_processor/core/interpreter/BUILD.gn`
- Purpose: GN build definition for the interpreter subsystem, its test utilities, unit tests, and optional benchmarks.
- Important configuration: `source_set("interpreter")` packages the bytecode VM sources; `source_set("bytecode_interpreter_test_utils")` is `testonly`; `perfetto_unittest_source_set("unittests")` builds `bytecode_interpreter_unittest.cc`; `source_set("benchmarks")` is gated by `enable_perfetto_benchmarks`.
- Dependencies: core interpreter code depends on base, regex, containers, glob util, common, and util modules; tests and benchmarks additionally depend on dataframe and gtest/benchmark targets.
- Integration role: clearly separates production VM code from reusable test parsing/helpers, which benchmarks also consume.
- Risks: benchmark coverage is compile-time optional, so performance-sensitive heuristics in the implementation may not be continuously exercised in all builds.
- Study notes: this file is the quickest map of subsystem boundaries and which source files are considered public production surface vs support code.
