# Research: sources/perfetto/src/protozero/descriptor_diff/BUILD.gn

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protozero/descriptor_diff/BUILD.gn`
- Purpose: build rules for descriptor-diff library, CLI, and tests.
- Key symbols/config: `perfetto_host_executable("protozero_descriptor_diff")`, `source_set("lib")`, and `perfetto_unittest_source_set("unittests")`.
- Dependencies/integration: host tool depends on base/version plus library; library depends on protozero core and `descriptor.pbzero`.
- Risks/study notes: explicit host executable indicates this is build-time/tooling-oriented, not target-runtime-only code.
