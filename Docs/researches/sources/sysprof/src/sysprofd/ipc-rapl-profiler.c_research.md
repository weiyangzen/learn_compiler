# Research: sources/sysprof/src/sysprofd/ipc-rapl-profiler.c

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprofd/ipc-rapl-profiler.c`
- Purpose: D-Bus profiler implementation that samples Intel/CPU power data via `turbostat` and writes it into a Sysprof capture stream.
- Important symbols/configuration: `IpcRaplProfiler` tracks `SysprofTurbostat`, capture writer, dynamically assigned counter IDs, mutex, and polling source; `CounterId` maps `(core,cpu)` to a base counter ID; `ipc_rapl_profiler_handle_start/stop()` implement the profiler interface.
- Dependencies/integration: generated `IpcProfilerSkeleton`, Polkit auth on `org.gnome.sysprof3.profile`, `SysprofCaptureWriter`, periodic polling with `g_timeout_add_seconds`, and `sysprof_turbostat_*()` for sample acquisition.
- Risks/study notes: `on_sample_cb()` mutates writer/counter state without taking `self->mutex`, while start/stop paths do lock, so concurrent callback vs stop is a thread-safety concern; `g_find_program_in_path("turbostat")` is only used as an availability check; counters are created lazily per `(core,cpu)` tuple and flushed after each batch.
