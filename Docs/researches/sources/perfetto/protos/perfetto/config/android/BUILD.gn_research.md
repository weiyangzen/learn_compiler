# Research: sources/perfetto/protos/perfetto/config/android/BUILD.gn

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/config/android/BUILD.gn`
- Purpose: GN target for Android-specific trace config protos.
- Important configuration: depends on `../../common:@TYPE@`; bundles Android configs such as log, polled state, input events, protolog, SurfaceFlinger, packages/users, modem, etc.
- Integration role: Android submodule of the broader `config` proto tree.
- Risks: adding/removing Android data sources requires updating both this manifest and higher-level config dependencies.
