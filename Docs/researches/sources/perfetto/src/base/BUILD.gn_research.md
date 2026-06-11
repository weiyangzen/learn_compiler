# Research: sources/perfetto/src/base/BUILD.gn

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/BUILD.gn`
- Purpose: central build manifest for Perfetto base utilities, auxiliary components (`clock_snapshots`, `version`, `unix_socket`), tests, and benchmarks.
- Important config: large platform-conditioned source lists (`_subprocess_supported`, IPC, crash dump, version header generation, benchmark toggles); `base` re-exports `include/perfetto/base` and `include/perfetto/ext/base`.
- Integration/risks/study notes: this file defines much of the repo’s low-level portability surface. Study it when tracing missing symbols or coverage gaps, because enabled features and even available classes vary significantly with GN args and OS flags.
