# Research: sources/mold/third-party/tbb/examples/parallel_reduce/convex_hull/convex_hull.hpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_reduce/convex_hull/convex_hull.hpp`
- Purpose: Shared configuration, geometry types, random point generation, timing, and CLI/report helpers for convex-hull examples.
- Key symbols/configuration: Namespaces `cfg` and `util`, `point<T>`, `edge<Index>`, `rng`, `GenerateRNDPoint`, `cross_product`, `ParseInputArgs`, `WriteResults`, grain sizes and `numberOfPoints`.
- Dependencies/integration: Included by both benchmark and sample implementations; uses common utility CLI/timing helpers and TBB tick timing.
- Risks/study notes: Defines non-`inline` namespace globals/functions in a header, which is safe only because each executable compiles it into a single linkage unit set; `OUTPUT` is shared mutable global for verbose tracing.
