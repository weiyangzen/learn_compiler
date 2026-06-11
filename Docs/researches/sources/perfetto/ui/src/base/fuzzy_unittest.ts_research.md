# Research: sources/perfetto/ui/src/base/fuzzy_unittest.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/fuzzy_unittest.ts`
- Purpose: defines expected fuzzy search behavior and highlighting examples.
- Important coverage: empty query returns all items in original order, exact/approximate/case-insensitive matches, camelCase tokenization, and `fuzzyMatch` segment output.
- Dependencies: `FuzzyFinder`, `fuzzyMatch`.
- Integration role: guards both search filtering and UI highlighting semantics.
- Risks: no direct tests for `computeHighlightSegments`; ranking order is mostly left loose except empty search.
- Study notes: approximate match tests accept partial segment arrangements, acknowledging non-unique valid highlights.
