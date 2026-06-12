# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/syntax_editor/edit_algo.rs

## Purpose
Applies `SyntaxEditor` changes to a mutable clone while preserving dependent edit targets, changed elements, and annotations.

## Important APIs/data structures
`apply_edits` is the core entry point. Internal structures include `DependentChange`, `ChangedAncestor`, `ChangedAncestorKind`, and `TreeMutator`. `report_intersecting_changes` formats diagnostics for invalid overlapping replacements.

## Control flow
Changes are sorted by range, depth, and kind. Replace ranges are checked for disjointness. The algorithm separates independent, dependent, and outdated changes; maps targets into a mutable clone; clones/deduplicates inserted elements; upmaps dependent targets through `SyntaxMapping`; applies splices/detaches/replacements; then groups propagated annotations.

## Dependencies
Depends on `SyntaxEditor`, `SyntaxEdit`, `Change`, `ChangeKind`, `PositionRepr`, `SyntaxMapping`, `MissingMapping`, `SyntaxNodePtr`, rowan mutation APIs, and `rustc_hash`.

## Integration points
Called only by `SyntaxEditor::finish`. It consumes factory mappings created while building replacement syntax.

## Risks
Dependent edits under `ReplaceAll` or `ReplaceWithMany` are unimplemented. Missing mappings are treated as unreachable in dependent edit paths. Intersecting changes return the original root with no changed elements after reporting.

## Test/build signals
Syntax editor tests cover dependent inserts/replacements and annotation propagation; overlapping edit behavior relies on diagnostics from this module.
