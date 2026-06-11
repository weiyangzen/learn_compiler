# Research: sources/perfetto/meson.build

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/meson.build`
- Purpose: Meson build entry for the Perfetto SDK release artifact, not the full repository.
- Important configuration: errors if `sdk/` is absent; builds static library `perfetto` from `sdk/perfetto.cc` with `-std=c++17`; links threads and Android `log` when applicable; installs `perfetto_trace.proto` and exports `pkgdatadir`.
- Dependencies: Meson `fs` module, C++ compiler, thread library, optional Android log lib.
- Integration role: alternate consumption path for SDK users on release tags.
- Risks: intentionally unusable on non-release checkouts; only one source file is built here, so repo users expecting full Perfetto will be surprised.
- Study notes: `declare_dependency()` exposes both include dirs and installed proto path for downstream consumers.
