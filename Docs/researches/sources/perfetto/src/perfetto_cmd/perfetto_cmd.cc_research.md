# Research: sources/perfetto/src/perfetto_cmd/perfetto_cmd.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/perfetto_cmd.cc`
- Purpose: main CLI implementation for trace start/stop/query/attach/detach/clone/upload flows.
- Important symbols: `PerfettoCmd::ParseCmdlineAndMaybeDaemonize`, `ConnectToServiceAndRun`, `OnConnect`, `OnTraceData`, `ReadbackTraceDataAndQuit`, `FinalizeTraceAndExit`, clone helpers, and query rendering logic. Features include pbtxt parsing, notes injection, background-wait pipes, clone snapshot triggers, bugreport cloning, and output file management.
- Dependencies/integration: sits at the boundary between user CLI, `TraceConfig`, IPC consumer endpoint, Android stats logging, trigger producer mode, and `PacketWriter`. It also integrates with observable events for “all data sources started” and clone-trigger hits.
- Risks/study notes: this file contains substantial policy, not just plumbing. Notable sharp edges are extensive option exclusivity rules, platform-specific branches, intentional legacy behaviors (some service errors still exit successfully), and concurrency around snapshot cloning via secondary `PerfettoCmd` instances and shared `getopt` state.
