# Research: sources/perfetto/test/cmdline_integrationtest.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cmdline_integrationtest.cc`
Purpose: end-to-end GTest coverage for the `perfetto` and `trigger_perfetto` command-line binaries, especially config parsing, trigger flows, clone/snapshot/bugreport paths, and file overwrite behavior. Important symbols: `PerfettoCmdlineTest`, `ExecPerfetto`, `ExecTrigger`, `RunBugreportTest`, `CreateTraceConfigForTest`, `CreateTraceConfigForBugreportTest`, `RandomTraceFileName`, and helpers that parse `protos::gen::Trace` and inspect trigger/config packets. Dependencies: `TestHelper`, fake producer plumbing, `Exec`, bugreport-path helpers, trigger/config/trace protos, and bytecode filtering. Integration role: this is the main behavioral spec for CLI-to-service interaction and trace file semantics. Risks/study notes: tests rely on process/thread timing, file polling, stderr substrings, and the rule that no new `Exec` objects may be created after starting the service because post-fork deadlock is a known hazard.
