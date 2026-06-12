# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/trait_impl_missing_assoc_item.rs

## Purpose
This handler reports trait implementations that omit required associated constants, types, or functions.

## Important APIs/data structures
It consumes `hir::TraitImplMissingAssocItems`, formats `d.missing` with `itertools::Itertools`, uses `hir::AssocItem`, `InFile<ast::Impl>`, and emits rustc hard error `E0046`.

## Control flow
The handler formats every missing item as ``const name``, ``type name``, or ``fn name`` and builds a single diagnostic message. The reported range is adjusted to the implemented trait syntax inside the impl header when possible.

## Dependencies
The file depends on HIR trait-impl completeness analysis, HIR name display, and syntax access to the impl's trait reference.

## Integration points
It bridges missing-associated-item HIR diagnostics into the IDE with a rustc-compatible error code. Unlike the redundant-associated-item handler, it does not generate stubs.

## Risks
No quick fix is present, so the handler cannot help generate required members. Message correctness depends on upstream filtering of defaulted items and negative impls.

## Test/build signals
Tests cover required and default associated items, const/type/function combinations, negative impls, and formatting of multiple missing items.
