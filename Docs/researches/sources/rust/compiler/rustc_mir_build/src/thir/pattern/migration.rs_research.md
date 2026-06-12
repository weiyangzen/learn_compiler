# Research: sources/rust/compiler/rustc_mir_build/src/thir/pattern/migration.rs

## Purpose
This file constructs diagnostics and suggestions for migrating Rust 2021 pattern binding-mode behavior to forms valid in Rust 2024. It runs during THIR pattern lowering for patterns already flagged by HIR type checking as Rust-2024-incompatible.

## Important APIs and Data Structures
`PatMigration` tracks multipart suggestions, counts of reference patterns and binding modes, the current default binding mode span, labels explaining where implicit borrowing arose, and the `Rust2024IncompatiblePatInfo` collected by type checking.

`PatMigration::new` initializes state from type-checker migration info.

`emit` produces either a hard error when a relevant span is edition 2024 or the `RUST_2024_INCOMPATIBLE_PAT` future-incompatibility lint on earlier editions.

`visit_implicit_derefs`, `visit_explicit_deref`, `leave_ref`, and `visit_binding` are called by pattern lowering to track how implicit reference matching changes the default binding mode and to build suggestions.

## Control Flow
Pattern lowering creates a `PatMigration` for a root pattern if `TypeckResults::rust_2024_migration_desugared_pats` has migration info for that HIR id.

When lowering an adjusted pattern with implicit derefs, `visit_implicit_derefs` records inserted reference-pattern suggestions unless the fix is to elide modes. It also updates the tracked default binding mode when implicit deref of references changes it.

When lowering an explicit `&` or `&mut` pattern, `visit_explicit_deref` labels any by-ref default binding mode that the explicit pattern consumes and resets the mode to by-value for the nested pattern. `leave_ref` restores the previous mode when leaving that nested scope.

When lowering a binding, `visit_binding` either removes explicit binding modifiers under an implicit by-ref mode or inserts `ref`/`ref mut` when building a fully explicit suggestion.

At the end of root pattern lowering, `emit` formats primary labels, explanatory default-binding-mode notes, and a multipart suggestion.

## Dependencies
The file depends on `rustc_middle::ty::Rust2024IncompatiblePatInfo`, pattern binding-mode data from HIR/typeck, `rustc_errors` diagnostic machinery, `rustc_lint_defs::builtin::RUST_2024_INCOMPATIBLE_PAT`, and edition checks on spans.

It is driven by `pattern/mod.rs`, which calls the visit methods while lowering implicit derefs, explicit reference patterns, and bindings.

## Integration Points
The migration logic is intentionally coupled to pattern lowering because lowering already walks the pattern in the order needed to reconstruct default binding mode changes. HIR type checking decides which patterns need migration and supplies the invalid spans and flags; this file formats the user-facing diagnostic.

The output integrates with lint infrastructure before Rust 2024 and with hard errors in Rust 2024 code.

## Risks
The file duplicates parts of HIR type checking's default binding mode logic. A FIXME notes that feature-gated changes to reference pattern behavior can make explanatory labels wrong if the duplicate logic diverges.

Multipart suggestions depend on precise spans for bindings, identifiers, and implicit deref insertion points. Macro-generated spans degrade applicability to `MaybeIncorrect`.

The code assumes at least one suggestion part for actionable diagnostics, guarded by a debug assertion but tolerant at runtime.

## Test and Build Signals
Relevant UI tests should cover Rust 2021 lints, Rust 2024 hard errors, nested reference patterns, explicit `ref`/`ref mut`/`mut` modifiers, eliding modes, fully explicit reference suggestions, macro spans, and nested patterns where default binding mode is restored.

Build signals include changes to `BindingMode`, `ByRef`, `PatAdjustment`, `Rust2024IncompatiblePatInfo`, or lint diagnostic APIs.
