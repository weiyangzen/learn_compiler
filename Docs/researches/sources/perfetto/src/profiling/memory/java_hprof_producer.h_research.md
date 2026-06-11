# Research: sources/perfetto/src/profiling/memory/java_hprof_producer.h

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/java_hprof_producer.h`
- Purpose: declares the producer-side control object for Java HPROF triggering and the per-datasource state holder.
- Important symbols/config: `State` enum (`kNotStarted`..`kConnected`), nested `DataSource`, `ConnectWithRetries`, `SetProducerEndpoint`, `DoContinuousDump`, `data_sources_`, `weak_factory_`.
- Dependencies/integration: inherits Perfetto `Producer`; depends on tracing IPC/core types, `JavaHprofConfig` generated proto, and `base::TaskRunner`.
- Risks/study notes: `DataSource` stores a mutable PID set plus copied configs, so behavior is snapshot-based per datasource instance; `weak_factory_` is deliberately last, indicating async callback invalidation is part of the class contract.
