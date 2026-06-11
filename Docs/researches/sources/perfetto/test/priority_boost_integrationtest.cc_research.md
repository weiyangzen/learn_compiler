# Research: sources/perfetto/test/priority_boost_integrationtest.cc

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/priority_boost_integrationtest.cc`
- Purpose: integration test for trace-session priority boosting on `traced` and `traced_probes`, with dual execution modes: real Android/Linux daemon processes or in-process Linux threads under `PERFETTO_START_DAEMONS`.
- Important symbols: `PerfettoPriorityBoostIntegrationTest`, `MockSchedOsHooks`, `CreateTraceConfigWithDataSourcePriorityBoost`, `TestHelperStartTraceAndWaitForTraced`, `GetRealSchedInfo`. It overloads `==`/`<<` for `base::SchedOsHooks::SchedOsConfig` to make gtest assertions readable.
- Dependencies/integration: uses `TestHelper`, `ProbesProducerThread`, generated `PriorityBoostConfig`/`TraceConfig` protos, and `base::ScopedSchedBoost::ResetForTesting`. On Android it inspects `/proc/<tid>/stat`; in daemon-start mode it intercepts scheduler changes with a mock.
- Risks/study notes: relies on fixed `/proc/stat` field positions and exact scheduler/nice expectations (`FIFO 42`, `nice -7`, `nice -13`), so kernel or implementation changes could break it. `first_time` service startup caching in `TestHelperStartTraceAndWaitForTraced` also makes ordering/statefulness worth remembering.
