# Research: sources/rust/compiler/rustc_mir_transform/src/coverage/spans.rs

## Purpose

`spans.rs` refines raw MIR and expansion-derived spans into final ordinary code coverage mappings. It filters spans to the function body, accounts for macros/desugarings, removes holes and bad overlaps, makes empty spans usable when possible, and merges adjacent same-BCB spans.

## Important APIs and Data Structures

- `extract_refined_covspans(tcx, hir_info, graph, expn_tree, mappings)` appends `MappingKind::Code` entries.
- `single_covspan_for_child_expn()` summarizes selected child expansions into one covspan.
- `discard_spans_overlapping_holes()` removes covspans that overlap nested-body holes.
- `remove_unwanted_overlapping_spans()` keeps overlapping spans only when BCBs align.
- `Covspan` stores a `Span` and `BasicCoverageBlock`.
- `Hole` wraps excluded spans and supports merging.

## Control Flow

Async functions are special-cased: only the signature span maps to `START_BCB`, because the outer MIR body represents a future wrapper. For normal functions, the body expansion-tree node supplies raw spans and child expansions. Child bang macros and `await` choose the least-dominated BCB; other expansions choose the most-dominated BCB. Spans are filtered to the body context and range, signature/body-start spans are added, covspans are sorted and deduplicated by span with dominator preference, holes are sorted and merged, overlaps with holes are discarded, unwanted overlaps are removed, empty spans are enlarged to adjacent braces if possible, and eligible adjacent same-BCB spans are merged before emitting mappings.

## Dependencies

The file depends on `Mapping` and `MappingKind`, `START_BCB`, `TyCtxt`, `SourceMap`, span/expansion kinds, local `ExpnTree` and `SpanWithBcb`, `CoverageGraph`, and `ExtractedHirInfo`.

## Integration Points

`mappings.rs` calls this before branch mapping extraction. `hir_info.rs` supplies body/signature/hole spans. `expansion` supplies expansion-tree nodes with body spans, call sites, child expansions, and min/max BCBs. The output is stored in `FunctionCoverageInfo.mappings`.

## Risks

The overlap and expansion heuristics trade precision for robustness. Dropping context-mismatched spans avoids bad mappings but can lose coverage in macro edge cases. Deduplicating equal spans keeps only one BCB, preferring the most dominated node, which can be inaccurate for non-dominating control flow. Empty-span enlargement assumes ASCII `{` and `}` byte positions. Async mapping is intentionally sparse and depends on signature span quality.

## Test and Build Signals

Important signals include coverage span tests for macros, async functions, closures/nested holes, empty function bodies, adjacent braces, overlapping MIR spans, equal spans from different BCBs, and `await` desugarings. Source-map failures in empty-span handling should result in dropped spans, not ICEs. Coverage map diffs should show stable, non-overlapping code regions.
