# Research: sources/perfetto/ui/src/core/event_set.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/event_set.ts`
- Purpose: generic immutable event-set algebra with typed keys/events, lazy refinement (`filter/sort/union/intersect`), materialization, and dual JS/SQL expression support.
- Important symbols: core types (`Primitive`, `KeySet`, `Event`, `EventSet`, `Expr`, `Filter`, `Sort`, `Direction`); implementations (`OptimisingEventSet`, `Naive*EventSet`, `EmptyEventSet`, `ConcreteEventSet`); optimization entrypoint `optimise`; expression classes (`Var`, `Constant`, `Eq`, `Lt`, etc.); helpers `cmpFromExpr`/`cmpFromSort`.
- Dependencies/integration: uses small base helpers (`arrayEquals`, `isArrayOf`, `intersect`, `isString`) only; designed as a reusable core abstraction not yet tied to a specific dataset backend in this file.
- Risks/study notes: many refinement operations fall back to full JS materialization/sorting/filtering; comments note missing prototype optimizations; `Var.freeVariables()` always uses `Null` placeholder type; `Constant.buildQueryFragment` performs naive SQL string quoting; helper `primativeToRank` is misspelled.
