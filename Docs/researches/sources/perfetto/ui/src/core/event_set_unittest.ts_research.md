# Research: sources/perfetto/ui/src/core/event_set_unittest.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/event_set_unittest.ts`
- Purpose: runtime unit tests for `EventSet` behavior and sort comparators.
- Important symbols: covers `EmptyEventSet`, `ConcreteEventSet`, unions/intersections, filtering with `eq(v(...), c(...))`, ascending/descending sorts, and cross-type ordering rules in `cmpFromExpr`/`cmpFromSort`.
- Dependencies/integration: validates semantics documented in `event_set.ts`, especially null/number/bool/bigint/string ordering and equality coercions like `1 == true`.
- Risks/study notes: tests intentionally codify JS-loose equality behavior inside comparators, which may surprise consumers expecting strict SQL-like typing.
