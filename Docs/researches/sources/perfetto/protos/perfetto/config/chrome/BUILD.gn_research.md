# Research: sources/perfetto/protos/perfetto/config/chrome/BUILD.gn

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/chrome/BUILD.gn`
GN target template for generating a scenario-specific proto library named `scenario_@TYPE@`. It imports Perfetto GN helpers, depends on `..:@TYPE@`, compiles `scenario_config.proto`, and emits a descriptor file `scenario_config.descriptor` rooted at that proto. Integration role is binary-tooling/build plumbing for Chrome scenario configs, with Chromium-specific `generator_visibility` widening when `build_with_chromium` is set. Risk is template misuse if `@TYPE@` substitution or dependency wiring is wrong.
