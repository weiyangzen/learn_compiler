# Research: sources/perfetto/src/base/ctrl_c_handler.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/ctrl_c_handler.cc`
- Purpose: installs a single process-wide Ctrl-C / termination handler across Windows and POSIX-like platforms.
- Important symbols: `InstallCtrlCHandler`, global `g_handler`, Windows console trampoline, POSIX `sigaction` setup for `SIGINT`/`SIGTERM`.
- Dependencies/integration/risks/study notes: callback execution happens from a signal/console-handler context, but the API does not enforce async-signal-safe behavior. There is only one global handler and no uninstall/reset path.
