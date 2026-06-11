# Research: sources/sysprof/src/sysprofd/sysprof-turbostat.c

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprofd/sysprof-turbostat.c`
- Purpose: thin wrapper around the external `turbostat` tool, parsing tab-separated power samples and surfacing them to callbacks.
- Important symbols/configuration: manual refcounted `SysprofTurbostat`; `sysprof_turbostat_start()` spawns `turbostat -T Celcius -i 100000`, captures stdout via `GIOChannel`, `sysprof_turbostat_sample()` sends `SIGUSR1`, and `sysprof_turbostat_watch_cb()` parses columns into `SysprofTurbostatSample`.
- Dependencies/integration: used by `ipc-rapl-profiler.c`; depends on GLib spawn, Unix signals, nonblocking IO, and stable `turbostat` column names like `PkgWatt`, `CorWatt`, `GFXWatt`, `RAMWatt`, `Core`, `CPU`.
- Risks/study notes: parsing checks `errno == ERANGE` without visibly resetting `errno` before each conversion; child shutdown sends `SIGTERM` but there is no visible `waitpid()`/`g_spawn_close_pid()`, so child reaping deserves scrutiny; only `G_IO_IN` is watched, so EOF/error handling is minimal.
