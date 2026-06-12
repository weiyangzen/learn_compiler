# Research: sources/rust/compiler/rustc_middle/src/ty/typeck_results.rs

## Purpose
This file defines `TypeckResults<'tcx>`, the per-HIR-owner table of type checking outputs used after HIR type checking by diagnostics, THIR lowering, MIR construction, borrow checking, and migration lints.

## Important APIs/data structures
`TypeckResults` stores type-dependent resolutions, field indices, node types, node generic args, user-provided types/signatures, expression adjustments, pattern binding modes and adjustments, skipped reference patterns, closure origins/captures/fake reads, liberated function signatures, FRU field types, coercion-cast markers, used trait imports, hidden opaque types, coroutine predicates, region-dependent goals, transmute checks, closure size data, and `offset_of!` data.

Accessor wrappers `LocalTableInContext`, `LocalTableInContextMut`, `LocalSetInContext`, and `LocalSetInContextMut` enforce that keys have the same `OwnerId` as the table. User type structures include `CanonicalUserTypeAnnotation`, `CanonicalUserType`, `UserType`, and `UserTypeKind`.

## Control flow
`TypeckResults::new` initializes every table for a specific `hir_owner`. Accessors validate `HirId` ownership before reading or writing by `local_id`. Expression type queries return pre-adjustment types, while `expr_ty_adjusted` consults the final recorded adjustment. Pattern helpers inspect recorded binding modes to decide deref-pattern borrowing. `IsIdentity` walks canonical user args and checks that each argument maps to the matching canonical bound variable.

## Dependencies
The file depends on HIR node IDs and pattern structures, ABI indices, type canonicalization, MIR fake-read causes, THIR deref-pattern modes, obligation causes, and rustc data structures with stable hashing and unordered iteration.

## Integration points
THIR lowering and MIR building consume these results for lowered expression types, adjustments, pattern modes, closure captures, fake reads, FRU, transmute validation, and `offset_of!`. Diagnostics use tainting, user-provided type annotations, Rust 2024 pattern migration data, and trait import tracking.

## Risks
Using a `HirId` from the wrong owner can silently alias `ItemLocalId`; the explicit validation prevents that by ICEing. Missing table entries can be normal outside inference for some maps, but required accessors intentionally bug. Adjustment order and pattern binding modes must remain synchronized with typeck and THIR lowering.

## Test/build signals
Useful tests cover method resolution, overloaded operators, adjustments/autoderef, match ergonomics, Rust 2024 pattern migration, closures and captures, FRU normalization, `impl Trait` hidden types, transmute checks, `offset_of!`, and stable hashing/metadata serialization.
