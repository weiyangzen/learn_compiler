# Research: sources/perfetto/src/tracing/service/BUILD.gn

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/service/BUILD.gn`
- Purpose: build configuration for tracing service library, optional zlib compressor, unit tests, benchmarks, and a validator fuzzer.
- Important symbols/configuration: `source_set("service")` collects core service sources and proto/base deps; `enable_perfetto_zlib` gates `zlib_compressor`; `perfetto_unittest_source_set("unittests")` excludes `tracing_service_impl_unittest.cc` on Windows; `enable_perfetto_benchmarks` gates benchmark sources; `perfetto_fuzzer_test("packet_stream_validator_fuzzer")` wires fuzz target.
- Dependencies/integration: service target depends on tracing headers, protozero/filtering, core tracing service, base clock snapshots/version/regex, and Android-specific internals when enabled.
- Risks/study notes: this file is the authoritative visible map of which service components are platform-conditional and which tests/benchmarks exist for them.
