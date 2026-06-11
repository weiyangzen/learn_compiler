# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/predicated-pattern-order.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/predicated-pattern-order.td`
Purpose: regression test for pattern ordering when a generic predicate (`GISelPredicateCode`) is present. Important symbols are `aligned_store`, `MOVALIGNED`, and `MOVUNALIGNED`; dependencies are GlobalISel emitter infrastructure plus FileCheck for optimized and unoptimized tables. Integration role: verifies that adding `IPM_GenericPredicate` does not reorder otherwise-more-specific and less-specific store patterns, and that table optimization nests shared checks correctly. Risk/study note: sensitive to matcher ordering heuristics rather than semantics.
