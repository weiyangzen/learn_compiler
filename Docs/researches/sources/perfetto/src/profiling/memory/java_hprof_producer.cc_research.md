# Research: sources/perfetto/src/profiling/memory/java_hprof_producer.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/java_hprof_producer.cc`
- Purpose: implements the Perfetto `Producer` for `android.java_hprof`, managing traced connection lifecycle, datasource setup, PID discovery, and RT-signal-triggered Java heap dumps.
- Important symbols/config: `kJavaHeapprofdSignal = __SIGRTMIN + 6`, reconnect backoff constants, `kJavaHprofDataSource`, `DoContinuousDump`, `SetupDataSource`, `StartDataSource`, `OnDisconnect`, nested `DataSource::{CollectPids,SendSignal}`.
- Dependencies/integration: uses `ProducerIPCClient`, task-runner scheduling, `JavaHprofConfig`, `/proc` helpers (`ReadStatus`, `GetUids`, `FindPidsForCmdlinePatterns`, `RemoveUnderAnonThreshold`), and `CanProfile` guardrails; integrates by registering a tracing datasource and signaling target app processes with the tracing session id in `sigqueue`.
- Risks/study notes: reconnect path explicitly destroys/reconstructs `this` in place, so lifetime assumptions matter; periodic dumps rely on weak pointers to avoid use-after-free; PID selection is partly dynamic and permission-gated, so configuration changes can silently reduce coverage.
