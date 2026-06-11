# Research: sources/perfetto/ui/src/base/array_utils.ts

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/base/array_utils.ts`
- Purpose: grab-bag of small array helpers for equality, filtering, reordering, numeric extrema, and UI composition.
- Important symbols/config: notable exports are `range`, `allUnique`, `arrayEquals`, `isArrayOf`, `removeFalsyValues`, `moveArrayItem`, `valueIfAllEqual`, `intersperse`, `min`, and `max`.
- Dependencies/integration: standalone utilities with no imports; generic signatures are written to support type narrowing (`isArrayOf`) and flexible `ArrayLike` comparisons.
- Risks/study notes: `removeFalsyValues` intentionally drops `0`, `''`, and `NaN`, not just `null`/`undefined`; `moveArrayItem` mutates in place and does no bounds validation; `min`/`max` explicitly propagate `NaN`.
