# Research: sources/perfetto/ui/src/base/fuzzy.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/fuzzy.ts`
- Purpose: fuzzy search and highlighting utilities over arbitrary item lists.
- Important symbols: `FuzzyFinder`, `computeHighlightSegments`, `fuzzyMatch`, `camelCaseTokenize`, `FuzzySegment`, `FuzzyResult`.
- Dependencies: external `minisearch`.
- Integration role: powers approximate search/filter UX while also providing render-ready highlight spans.
- Risks: highlight logic is independent of MiniSearch ranking/tokenization and can highlight a different match path than the search engine used. `computeHighlightSegments` deduplicates indices but only highlights first substring hit per token.
- Study notes: tokenization splits on punctuation and camel-case boundaries, enabling queries like `memory` for `LiveMemory`.
