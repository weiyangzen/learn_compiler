# Research: sources/perfetto/src/tracing/service/clock.cc

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/service/clock.cc`
- Purpose: concrete clock dependency implementation for tracing service internals.
- Important symbols: `ClockImpl::GetBootTimeNs()` and `GetWallTimeNs()` delegate directly to `base::GetBootTimeNs()` / `base::GetWallTimeNs()`.
- Dependencies/integration: backs the injectable `Clock` interface used through `Dependencies`.
- Risks/study notes: trivial wrapper, useful mainly for tests/mocking and keeping time acquisition abstract.
