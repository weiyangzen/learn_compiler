# Research: sources/perfetto/gn/standalone/BUILDCONFIG.gn

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/standalone/BUILDCONFIG.gn`
Standalone GN build configuration entrypoint: sets default args like `is_debug`, detects OS/CPU, computes `is_cross_compiling`, chooses default configs for target types, and selects the default/host toolchains. It imports the standalone config stack and applies `default_configs` broadly to `source_set`, `static_library`, `shared_library`, and `executable`. Integration role is foundational; risk is that every standalone target inherits from this file, so mistakes here have repo-wide effects.
