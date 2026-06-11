# Research: sources/perfetto/src/android_stats/BUILD.gn

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/android_stats/BUILD.gn`
- Purpose: builds Android stats/logging support as `perfetto_atoms` (header-only enum carrier) and `android_stats` (helper implementation).
- Important config: `android_stats` always exposes `:perfetto_atoms`, but only adds `android_internal` loader/header deps when `is_android && perfetto_build_with_android`.
- Integration/risks/study notes: this target is mostly platform gating and packaging; behavior intentionally degrades to no-op outside Android-tree builds, so build flags decide whether statsd integration is present at all.
