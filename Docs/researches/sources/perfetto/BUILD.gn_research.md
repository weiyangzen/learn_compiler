# Research: sources/perfetto/BUILD.gn

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/BUILD.gn`
- Purpose: top-level GN aggregation file. It decides which Perfetto binaries, libraries, tests, tools, and helper groups become reachable from `all`/`default` based on feature flags and embedder mode.
- Important configuration: nearly every branch is gated by booleans from imported `gn/perfetto.gni` and `gn/test.gni`, including `enable_perfetto_platform_services`, `enable_perfetto_trace_processor`, `enable_perfetto_traceconv`, `perfetto_build_standalone`, `build_with_chromium`, `monolithic_binaries`, and Android/host/cross-compilation checks.
- Dependencies/integration: pulls targets from many subtrees (`src/...`, `protos/...`, `examples/...`, `test/...`, `ui`, `infra/perfetto.dev`). `all_targets` is the central accumulator that feeds the final `group("all")`.
- Integration role: bridges standalone Perfetto, Android-tree style builds, and Chromium embedding. It also defines two different `libperfetto` targets depending on context: Android/platform-services packaging vs Chromium `component("libperfetto")`.
- Risks: comments call out GN target discovery hazards; adding deps from another `BUILD.gn` can unintentionally drag incompatible targets into Chromium defaults. There is also acknowledged duplication/confusion around multiple `libperfetto` targets.
- Study notes: the file is best read as build-policy, not implementation. Follow feature-flag branches to understand what artifacts exist in each build mode, especially host-toolchain `traceconv`, Android CTS/VTS deps, and standalone-only CI/codegen checks.
