# Research: sources/rust/compiler/rustc_interface/src/proc_macro_decls.rs

## Purpose

This file provides the query that discovers the crate-local static item marked as the compiler's proc-macro declarations table. It is small but important for the proc-macro harness path because later analysis needs to know whether and where the generated proc-macro declaration static exists.

## Important APIs/Data Structures

- `proc_macro_decls_static(tcx, ()) -> Option<LocalDefId>` scans free HIR items and returns the `LocalDefId` of the item whose HIR id has `#[rustc_proc_macro_decls]`.
- `provide(providers)` installs `proc_macro_decls_static` into `rustc_middle::query::Providers`.
- `LocalDefId` identifies the local HIR owner containing the declarations static.

## Control Flow

The query initializes `decls` to `None`, iterates `tcx.hir_free_items()`, checks each item's `hir_id()` with `find_attr!(..., RustcProcMacroDecls)`, and records the owner def id when present. If multiple marked items exist, the last one seen wins, though normal compiler generation should create at most one. `provide` replaces only the corresponding provider slot while preserving the rest of the provider table.

## Dependencies

It depends on HIR item iteration, HIR attribute lookup, `TyCtxt`, and the query provider table from `rustc_middle`. The attribute it recognizes is produced elsewhere by proc-macro harness generation.

## Integration Points

`passes.rs` calls `proc_macro_decls::provide` during default provider setup and forces `tcx.ensure_ok().proc_macro_decls_static(())` in required analyses while looking for derive/proc-macro registration. Proc-macro crate validation and metadata/codegen paths can then refer to the discovered declarations item.

## Risks

- The query assumes the marker attribute is the source of truth; missed or duplicated attributes would mislead proc-macro registration.
- The "last match wins" behavior is benign under normal invariants but could obscure malformed HIR if invariants are violated.
- Any change to free-item iteration or generated harness attributes can break this query without local compile errors.

## Test/Build Signals

Signals come from proc-macro UI and run-pass tests, plus compiler tests that build proc-macro crates. A targeted build signal is `x test tests/ui/proc-macro` together with `x test compiler/rustc_interface` if provider wiring changes.
