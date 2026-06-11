# Research: sources/perfetto/src/profiling/common/producer_support.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/producer_support.cc`
- Purpose: authorization policy for whether a profiling producer may target a given UID/app.
- Important symbols: `CanProfile`, `CanProfileAndroid`, helpers `FindInPackagesList` and `AllPackagesProfileableByTrustedInitiator`. Android user builds distinguish platform UIDs, app UIDs, SDK sandbox UIDs, isolated UIDs, installer constraints, and session initiator trust level.
- Dependencies/integration: consumes `DataSourceConfig::session_initiator()`, Android build props, and `packages.list` parsing from traced probes.
- Risks/study notes: logic is intentionally conservative for isolated processes: trusted initiator may profile them only if every package is profileable/debuggable. Non-Android or non-platform builds bypass these checks entirely.
