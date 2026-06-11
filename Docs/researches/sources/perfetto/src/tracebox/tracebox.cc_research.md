# Research: sources/perfetto/src/tracebox/tracebox.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/tracebox/tracebox.cc`
- Purpose: implements a multi-applet launcher that can act as `traced`, `traced_probes`, `traced_perf`, `perfetto`, `trigger_perfetto`, or `websocket_bridge`, or run in autostart mode that spawns the needed services around `perfetto` CLI execution.
- Important symbols: `Applet` table `g_applets`, `PrintUsage`, `PrintTraceboxUsage`, and `TraceboxMain`. Manual mode dispatches based on `argv[0]` or `argv[1]`; autostart mode optionally strips `--system-sockets`, otherwise synthesizes process-unique socket names and exports them via environment variables.
- Integration/dependencies: uses `base::Subprocess`, `Pipe`, `SetEnv`, traced service entrypoints, `PerfettoCmd`, and platform buildflags. On non-Windows it synchronizes startup via notify pipes and arranges process groups so Ctrl-C hits the CLI but not the daemons directly.
- Risks/study notes: autostart is platform-limited; startup failure handling is fatal once child notify messages differ from `"1"`; the comment about daemonization includes a typo (`damonized`) but describes an important ownership model where background CLI owns subprocess lifetime.
