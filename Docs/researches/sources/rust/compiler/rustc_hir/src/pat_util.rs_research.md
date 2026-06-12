# Research: sources/rust/compiler/rustc_hir/src/pat_util.rs

## Purpose
Provides pattern traversal utilities and an iterator adapter for pattern fields with `..` gaps. These helpers support binding extraction, variant dependency analysis, and explicit `ref` binding detection.

## Important APIs/Data Structures
- `EnumerateAndAdjust<I>` wraps `Enumerate<I>` and adjusts indexes after a gap.
- `EnumerateAndAdjustIterator::enumerate_and_adjust(expected_len, gap_pos)` calculates missing gap length for exact-size iterators.
- Methods on `hir::Pat`: `each_binding`, `each_binding_or_first`, `simple_ident`, `necessary_variants`, and `contains_explicit_ref_binding`.

## Control Flow
`EnumerateAndAdjust::next` yields original indexes before the gap and shifted indexes after it. Pattern methods use HIR pattern walking. `each_binding_or_first` handles or-patterns specially by visiting only the first non-never branch. `necessary_variants` walks pattern paths and tuple/struct patterns, collects enum variant `DefId`s, and deduplicates with `DefIdSet` while preserving first-seen order.

## Dependencies
Uses HIR pattern types (`PatKind`, `BindingMode`, `HirId`), resolution data (`Res`, `DefKind`, `CtorOf`), and span/identifier types from `rustc_span`.

## Integration Points
Consumers in type checking, diagnostics, and exhaustiveness logic can query bindings or variant requirements without open-coding HIR traversal. The iterator adapter is useful for tuple/slice/struct patterns where `..` changes positional correspondence.

## Risks
`enumerate_and_adjust` assumes `expected_len >= actual_len`; invalid callers can underflow `gap_len`. `each_binding_or_first` intentionally ignores later or-pattern alternatives, so callers must only use it when first-alternative binding semantics are desired. `contains_explicit_ref_binding` notes a FIXME around default match binding modes.

## Test/Build Signals
No direct tests here. Indirect signals include pattern-binding diagnostics, or-pattern behavior, and match checking tests.
