# Research: sources/rust/src/librustdoc/passes/strip_hidden.rs

## Purpose
This pass removes or marks as stripped all items hidden by `#[doc(hidden)]`, including inherited hiddenness through modules and reexport chains.

## Important APIs/Data Structures
`STRIP_HIDDEN` describes the pass. Its local `Stripper` tracks retained item ids, whether retained should be updated during recursion, `TyCtxt`, whether the traversal is inside a hidden item, and the current reexport source. It reuses shared `ImplStripper` after the first phase.

## Control Flow
`strip_hidden` first folds the crate with the local `Stripper`, collecting retained visible items. Imports are dropped if their source or reexport chain is doc-hidden. Hidden structs fields, variants, and modules become stripped placeholders so omitted-items markers and impl discovery still work; other directly hidden items are removed, while descendants of hidden items may become stripped. A second `ImplStripper` pass removes impls that reference stripped items.

## Dependencies
The pass depends on clean item APIs, `inherits_doc_hidden`, `reexport_chain`, `strip_item`, `DocFolder`, `ImplStripper`, `TyCtxt`, and rustc def ids.

## Integration Points
It runs when hidden items are not explicitly requested. It contributes the retained set consumed by impl stripping and preserves enough stripped module structure for later documentation effects.

## Risks
Reexported modules and inline items need special handling so hiddenness is checked against original parents when appropriate. Incorrect retained tracking while recursing into stripped modules could keep impls for hidden items.

## Test/Build Signals
No unit tests are present. Coverage should come from rustdoc tests for `doc(hidden)`, hidden reexports, hidden modules, and impl retention.
