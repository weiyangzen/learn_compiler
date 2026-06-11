# Research: sources/perfetto/ui/src/base/generic_set.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/generic_set.ts`
- Purpose: set-like container for compound objects via string interning.
- Important symbols: `GenericSet<T>`, `interner`, `backingMap`, `has/add/delete/values`.
- Dependencies: native `Map`.
- Integration role: workaround for structural-object equality limits of native `Set`.
- Risks: correctness depends entirely on the provided interner being injective and stable; no size/clear/iteration protocol beyond `values()`.
- Study notes: stored values are the original `T`, keyed by interned string.
