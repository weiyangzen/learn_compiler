# Research: sources/sysprof/src/sysprof-agent/sysprof-agent.c

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof-agent/sysprof-agent.c`
- Purpose: command-line helper that sets up a profiling session, optionally spawns a subprocess, exposes D-Bus methods to control it, and writes a capture.
- Important symbols/config:
  - Global options control fd-based IPC, spawn environment, output path, and enabled instruments (`--cpu`, `--perf`, `--memprof`, `--tracefd`, `--scheduler`, bus monitors, power profile, etc.).
  - `IpcAgentImpl` subclasses `IpcAgentSkeleton`; handlers `handle_force_exit()` and `handle_send_signal()` forward control to the recorded subprocess.
  - `split_argv()` separates agent args from the command after `--`.
  - Async flow: `sysprof_profiler_record_async()` -> `sysprof_agent_record_cb()` -> `sysprof_recording_wait_async()` -> `sysprof_agent_wait_cb()`.
- Dependencies: GLib/GIO Unix streams, generated `ipc-agent.h`, `sysprof.h`, D-Bus, subprocess/spawn APIs.
- Integration role: remote-side execution wrapper for sysprof-controlled profiling sessions, likely used by IDE or privileged controller workflows.
- Risks:
  - `if (sub_argc >= 0)` is always true after initialization, so it always constructs a `SysprofSpawnable`, even with no command args.
  - `system_bus = g_bus_get_sync(..., NULL, NULL)` drops its `GError`, so `warn_error()` cannot report failures for that call.
  - `pty_fd` exists globally but is never populated in visible code.
- Study notes: agent mirrors much of `sysprof-cli` instrument setup, but adds private P2P D-Bus export and subprocess exit-status propagation.
