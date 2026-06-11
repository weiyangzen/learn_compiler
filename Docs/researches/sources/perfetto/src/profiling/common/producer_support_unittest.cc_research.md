# Research: sources/perfetto/src/profiling/common/producer_support_unittest.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/producer_support_unittest.cc`
- Purpose: tests Android profiling authorization matrix.
- Important symbols/tests: covers userdebug bypass, debuggable apps, profileable/profileable-from-shell flags, installer constraints, multi-user UID offsets, SDK sandbox mapping, and isolated process conservative rules.
- Dependencies/integration: synthesizes `packages.list` lines and `DataSourceConfig` initiator values to verify policy without platform services.
- Risks/study notes: tests document the security contract better than the header: trusted-system vs shell initiators differ materially, especially on user builds.
