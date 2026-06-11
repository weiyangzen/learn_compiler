# Research: sources/perfetto/src/protozero/filtering/BUILD.gn

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protozero/filtering/BUILD.gn`
- Purpose: GN build graph for proto filtering components, utilities, tests, fuzzers, and benchmarks.
- Key symbols/config: source sets for `message_filter`, `message_filter_config`, parser/generator/common/string_filter`, test-only `filter_util`, generated descriptor targets, and conditional protobuf-full tests.
- Dependencies/integration: shows layering between bytecode parser/generator, string filtering, descriptor-based utilities, and config adapters.
- Risks/study notes: some tests are skipped on component-build combinations mixing protobuf-full and lite, which hints at build-environment sensitivity.
