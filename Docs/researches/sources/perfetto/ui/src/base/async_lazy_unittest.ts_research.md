# Research: sources/perfetto/ui/src/base/async_lazy_unittest.ts

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/base/async_lazy_unittest.ts`
- Purpose: tests failure non-caching, concurrent first-wins behavior, value exposure, and reset for `AsyncLazy`.
- Important symbols/config: `slowFactory()` returns `Result<number>` after a deferred tick; test asserts NaN/Infinity failures do not persist, while concurrent factories all resolve to the first successful value.
- Dependencies/integration: depends on `deferred` plus `errResult`, `okResult`, and `Result`.
- Risks/study notes: behavior when the factory rejects instead of returning `errResult(...)` is not covered here; the test intentionally demonstrates that later concurrent factories are ignored once one call is in flight.
