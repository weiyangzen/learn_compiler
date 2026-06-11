# Research: sources/sysprof/src/sysprof-cli/sysprof-cli.c

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof-cli/sysprof-cli.c`
- Purpose: primary command-line recorder/merger for Sysprof captures.
- Important symbols/config:
  - Options cover recording target, spawn environment, output overwrite, instrument toggles, trace-fd injection, power profile, capture merging, custom buffer size, user-space unwinding stack size, debuginfod, and sysprofd privilege acquisition.
  - `merge_files()` concatenates multiple captures through `SysprofCaptureReader`/`Writer` and writes binary output to stdout.
  - `add_trace_fd()` creates spawnable trace FDs and immediately adds matching `sysprof_tracefd_consumer_new()` instruments.
  - Async record/wait callbacks mirror the agent flow.
- Dependencies: GLib, gettext, `libdex`, `sysprof.h`, optional polkit and systemd, private `_sysprof_write`.
- Integration role: end-user CLI front end for recording, spawning profiled commands, and postprocessing capture bundles.
- Risks:
  - `g_unix_signal_add(SIGINT, ..., main_loop)` is called before `main_loop` is initialized, then called again later; early handlers receive a null user datum.
  - merge path writes via temp file and `g_file_get_contents()`, so large merged captures are buffered in memory.
  - many features depend on preload/shared-object names built from `PACKAGE_LIBDIR` and `API_VERSION_S`.
- Study notes: `speedtrack` support is implemented by adding `libsysprof-speedtrack-*.so` to `LD_PRELOAD`; no direct logic here beyond spawnable setup.
