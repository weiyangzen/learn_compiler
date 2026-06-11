# Research: sources/perfetto/gn/perfetto_check_build_deps.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/perfetto_check_build_deps.gni`
Template that conditionally runs `tools/install-build-deps --check-only` in standalone builds unless explicitly skipped. It emits a stamp-like output file and can take extra args/inputs from the invoker. Integration role is pre-build environment validation; study point is that it degrades to a no-op group outside standalone or when checks are skipped.
