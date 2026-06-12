# Research: sources/rust/compiler/rustc_ty_utils/src/nested_bodies.rs

## Purpose

`nested_bodies.rs` provides the `nested_bodies_within` query. It collects local nested body owners that are type-checked under a given root item.

## Important APIs and Data Structures

- `nested_bodies_within` returns a `ty::List<LocalDefId>`.
- `NestedBodiesVisitor` stores `tcx`, the `root_def_id`, and accumulated `nested_bodies`.
- The visitor overrides `visit_nested_body`.

## Control Flow

The query fetches the HIR body owned by the root item, visits it, and records only nested bodies whose `typeck_root_def_id_local` equals the root. When a nested body is found, it recursively visits that body before pushing its owner id, which stores deeper nested bodies before their parents.

## Dependencies

The module depends on HIR intravisit, body-owner queries from `TyCtxt`, `LocalDefId`, and `Providers`.

## Integration Points

The query supports type checking and analyses that need to process nested closures, inline consts, or other bodies associated with the same type-checking root in dependency order.

## Risks

The ordering is intentionally post-order with children before parents; consumers may rely on that. Filtering by type-check root is important to avoid crossing into separately type-checked nested items.

## Test and Build Signals

Signals include nested closure/inline const tests that type-check under the expected root and query results that list nested bodies before their parent bodies. Compiler builds should not produce missing-body panics for valid item roots.
