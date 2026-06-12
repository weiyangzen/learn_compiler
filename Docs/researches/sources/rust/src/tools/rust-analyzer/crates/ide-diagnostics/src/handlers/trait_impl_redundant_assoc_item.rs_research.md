# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/trait_impl_redundant_assoc_item.rs

## Purpose
This handler reports associated items present in a trait impl but absent from the trait definition. It can offer a fix that adds a matching declaration to the trait when the trait is in the same crate.

## Important APIs/data structures
The input is `hir::TraitImplRedundantAssocItems`. The handler uses `HasSource`, `HirDisplay`, syntax associated-item APIs, `TextRange`, `SourceChangeBuilder`, `Assist`, `AssistId`, and `Label`.

## Control flow
The entry point identifies the redundant associated item kind, formats the diagnostic message, creates a candidate trait declaration string, maps the redundant item range to an original file range, and emits `E0407`. `quickfix_for_redundant_assoc_item` checks that the impl and trait are in the same crate, locates the trait source, chooses an insertion point using `find_insert_after`, and inserts the declaration into the trait body.

## Dependencies
The handler depends on HIR source lookup for trait and impl items, display rendering for functions/constants, syntax item-list traversal, and crate comparison through semantic scope.

## Integration points
It emits rustc-compatible diagnostics and uses IDE assists for a source change in the trait definition. The insertion order is coordinated with existing impl items so the new trait item lands near related declarations.

## Risks
Type alias declaration generation has an explicit FIXME for generic parameters and bounds. The fix is suppressed for traits outside the current crate. Insertion-order heuristics can be wrong around macros or unnamed associated macro calls.

## Test/build signals
Tests cover quick fixes for functions, constants, and type aliases, same-crate versus external trait definitions, insertion ordering, diagnostics without fixes, and no-fix behavior for unsupported cases.
