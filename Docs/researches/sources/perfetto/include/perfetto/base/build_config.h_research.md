# Research: sources/perfetto/include/perfetto/base/build_config.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/base/build_config.h`
- Central preprocessor feature matrix for OS, compiler, Android build flavor, and CPU architecture. It defines `PERFETTO_BUILDFLAG(flag)` indirection and includes generated `perfetto_build_flags.h` from the active build system.
- Integration is pervasive: nearly every header here branches on these macros. Risks: correctness depends on preprocessor environment and include-path selection for the generated flags header; unsupported targets fail at preprocess time.
