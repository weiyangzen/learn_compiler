# Research: sources/perfetto/ui/src/components/widgets/sql/details/details.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/details/details.ts`
- Purpose: generic schema-driven SQL details-tree renderer that fetches one row plus dependent arg sets and SQL-id references, then renders a `Tree`.
- Key symbols: `DetailsSchema` namespace builders, `Details`, `DataController`, `resolve()`, `renderValue()`, `SqlIdRefRenderer`, and internal resolved schema/index types.
- Integration: central abstraction for details tabs/widgets; ties together SQL row fetching, arg expansion (`getArgs`), typed renderers (`DurationWidget`, `TimestampWidget`, `SqlRef`), and registry-driven SQL references.
- Risks / study notes: fetch logic assumes row lookup by `WHERE id = ${this.id}` and builds SQL by interpolation; some render branches are intentionally lossy (`interval` currently only renders duration, not timestamp/thread context); async fetch side-effects redraw globally via `raf.scheduleFullRedraw()`.
