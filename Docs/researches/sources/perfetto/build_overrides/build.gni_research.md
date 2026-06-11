# Research: sources/perfetto/build_overrides/build.gni

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/build_overrides/build.gni`
- Purpose: tiny GN override file that distinguishes standalone Perfetto from Chromium-tree builds.
- Important configuration: sets `build_with_chromium = false` and warns not to declare other variables here.
- Dependencies/integration: imported implicitly by GN conventions when present; top-level `BUILD.gn` branches on `build_with_chromium`.
- Risks: comments imply Chromium uses a different absolute-path override mechanism, so this file must stay minimal to avoid drift.
- Study notes: this is a build-mode flag injection point, not a general config file.
