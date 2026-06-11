# Research: sources/perfetto/src/profiling/common/producer_support.h

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/producer_support.h`
- Purpose: declaration of profiler authorization helpers.
- Important symbols: `CanProfile` and testable `CanProfileAndroid`.
- Dependencies/integration: keeps callers independent from package-list parser details while allowing unit tests to inject build type and package list path.
- Risks/study notes: API surface is small but policy-heavy; subtle behavior comes from `DataSourceConfig::session_initiator()` and caller-provided `installed_by` filters.
