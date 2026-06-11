# Research: sources/perfetto/gn/standalone/BUILD.gn

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/standalone/BUILD.gn`
Standalone-build config hub defining warning policies, exception/RTTI/visibility modes, C++ standard configs, platform linker/compiler defaults, Android liblog injection, and build-deps checks. Important knobs are `extra_warnings`, `default`, `debug_noopt`, `release`, `executable`, and `shared_library`; this file shapes the standalone compilation ABI and diagnostics profile. Study note: many platform-specific flags live here rather than in `perfetto.gni`, so this is the practical toolchain policy file.
