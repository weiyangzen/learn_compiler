# Research: sources/perfetto/src/traced/service/service.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced/service/service.cc`
- Purpose: command-line/service bootstrap for `traced`: parses options, initializes tracing service IPC host, binds sockets, optionally adjusts permissions, starts builtin producer/watchdog, and runs the task loop.
- Important symbols/config: `PrintUsage`; `ServiceMain`; long options `--background`, `--version`, `--set-socket-permissions`, `--enable-relay-endpoint`; `TracingService::InitOpts`; `TRACED_NOTIFY_FD`; Android extension-descriptor loading and `sys.trace.traced_started`.
- Dependencies: IPC host/service, default socket helpers, watchdog, daemonization, file permissions, Android props, zlib compressor when enabled, `BuiltinProducer` in Android-tree builds.
- Integration role: main orchestration layer between environment/build flags and actual service runtime.
- Risks: multiple environment-dependent paths (`ANDROID_SOCKET_*`, `traced.relay_producer_port`, notify FDs) change startup behavior significantly; socket permission parsing is strict via `PERFETTO_CHECK`; removal/rebinding of named sockets can have external coordination implications.
- Study notes: relay endpoint can be forced either by flag or Android property. Builtin producer is only instantiated under `PERFETTO_ANDROID_BUILD`.
