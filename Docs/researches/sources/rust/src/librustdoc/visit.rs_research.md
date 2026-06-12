# Research: sources/rust/src/librustdoc/visit.rs

## Purpose
This file defines `DocVisitor`, a read-only visitor trait for traversing rustdoc's cleaned crate representation.

## Important APIs/Data Structures
`DocVisitor<'a>` provides overridable `visit_item`, `visit_mod`, and `visit_crate` methods. Non-overridable recursion helpers are `visit_inner_recur` and `visit_item_recur`. It operates over clean `Crate`, `Item`, `ItemKind`, `Module`, and nested item collections.

## Control Flow
The default `visit_crate` visits the root module and then external trait items. `visit_item` delegates to `visit_item_recur`, which unwraps `StrippedItem` and dispatches to `visit_inner_recur`. The recursion helper walks modules, fields, variants, trait items, impl items, and variant fields while treating leaf item kinds as terminals.

## Dependencies
The only explicit dependency is `crate::clean::*`, which supplies the entire clean IR enum and struct surface traversed by the visitor.

## Integration Points
Other rustdoc analyses can implement this trait when they need read-only traversal instead of mutation through `DocFolder`. It provides consistent traversal over stripped items and external traits.

## Risks
Implementors overriding a `visit_*` method must manually recurse, matching rustc visitor conventions. New `ItemKind` variants must be added here or traversal will become incomplete or fail to compile depending on match exhaustiveness.

## Test/Build Signals
No unit tests are present. Exhaustive matching gives compile-time signals when clean item variants change.
