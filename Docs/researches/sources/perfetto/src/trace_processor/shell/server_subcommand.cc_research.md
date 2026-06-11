# Research: sources/perfetto/src/trace_processor/shell/server_subcommand.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/server_subcommand.cc`
Purpose: implements `server`, starting either stdio or HTTP RPC service around a trace processor instance.

Important symbols/configuration: flags are `--port`, `--ip-address`, `--additional-cors-origins`. `Run` parses mode and optional initial trace, builds/configures trace processor, optionally preloads trace, then constructs an `Rpc` that can recreate processor state via platform callback. `stdio` runs `RunStdioRpcServer`; `http` runs `RunHttpRPCServer` when compiled in. Signal handling interrupts queries or writes metatrace on exit.

Dependencies/integration: depends on `rpc.h`, `stdiod.h`, optional `httpd.h`, and shared shell setup helpers.

Risks/study notes: HTTP availability is build-flag-dependent; SIGINT handling differs by mode and whether metatrace is enabled; `RunHttpRPCServer` is treated as non-returning and followed by `PERFETTO_FATAL`.
