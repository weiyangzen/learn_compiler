# Research: sources/perfetto/src/trace_redaction/filtering.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/filtering.cc`
- Purpose: concrete implementations of simple pid/event filters used by transforms.
- Important symbols: `PidFilter::~PidFilter`, `ConnectedToPackage::Includes`, `AllowAll::Includes`, `MatchesPid`.
- Dependencies: `Context.timeline`, `Context.package_uid`.
- Integration role: supplies reusable policy objects for packet transforms such as sched/process/perf filtering.
- Risks/study notes: `ConnectedToPackage` relies on `PERFETTO_DCHECK` rather than runtime validation, so callers must establish timeline/package invariants first.
