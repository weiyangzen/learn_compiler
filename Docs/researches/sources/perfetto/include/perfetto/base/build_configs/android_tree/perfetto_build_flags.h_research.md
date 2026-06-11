# Research: sources/perfetto/include/perfetto/base/build_configs/android_tree/perfetto_build_flags.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/base/build_configs/android_tree/perfetto_build_flags.h`
- Generated Android in-tree build flags header defining many `PERFETTO_BUILDFLAG_DEFINE_*` macros and a runtime `kPerfettoBuildFlags` table of boolean-valued flags.
- Integration hardcodes an Android-tree feature profile: IPC, heapprofd, traced perf, verbose logs, PCRE2 enabled, etc. Study note: expression-valued macros such as `PERFETTO_WATCHDOG` depend on OS macros from `build_config.h`.
