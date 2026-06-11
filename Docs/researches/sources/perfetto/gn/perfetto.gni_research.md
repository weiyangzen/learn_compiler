# Research: sources/perfetto/gn/perfetto.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/perfetto.gni`
Central GN policy file defining Perfetto’s build modes, feature flags, root-path logic, toolchain/environment assumptions, and a large set of cross-checking assertions. Important symbols are `perfetto_build_standalone`, `perfetto_build_with_android`, `perfetto_build_with_embedder`, `enable_perfetto_*` flags, and `perfetto_root_path`; later templates and BUILD files key off these values heavily. This is the main configuration contract for the repository, and the primary study risk is combinatorial complexity: many features are conditionally enabled/disabled based on OS, embedder mode, and generator mode.
