# Research: sources/rust/compiler/rustc_mir_build/src/thir/util.rs

## Purpose
This file contains a shared THIR lowering helper for recovering user-written generic type information and aligning it with the actual type associated with a HIR id.

## Important APIs and Data Structures
`user_args_applied_to_ty_of_hir_id(tcx, typeck_results, hir_id)` returns an optional `CanonicalUserType`.

The function reads `TypeckResults::user_provided_types`, then compares the HIR node's inferred type. For ADTs, it adjusts `UserTypeKind::TypeOf` from a tuple constructor def id to the ADT def id when necessary. For `FnDef`, it returns the user type unchanged. For any other inferred type, it treats the presence of a user-provided type as a compiler bug.

Important data structures are `CanonicalUserType`, `UserTypeKind::TypeOf`, ADT definitions, and HIR ids.

## Control Flow
The helper first looks up the user-provided type for the HIR id. If none exists, it returns `None`.

If the node type is an ADT and the user type is `TypeOf(did, _)`, it asserts that the def kind is a constructor, struct, enum, union, or variant, then rewrites the def id to the ADT definition id. This normalizes tuple constructor annotations to the type being constructed.

If the node type is a function definition, it returns the user type directly. Otherwise it calls `bug!` because callers should only request this helper for HIR ids with suitable types.

## Dependencies
This file depends on HIR ids and def kinds, `TyCtxt`, `TypeckResults`, `CanonicalUserType`, `UserTypeKind`, and the `assert_matches` macro.

It is used by expression and pattern lowering to preserve user generic arguments in THIR nodes.

## Integration Points
`thir/cx/expr.rs` calls this helper through `ThirBuildCx::user_args_applied_to_ty_of_hir_id` and `user_args_applied_to_res`. `thir/pattern/mod.rs` calls it when lowering variants, structs, and unit constructors.

The preserved `CanonicalUserType` flows into THIR ascriptions and user type fields, later supporting MIR construction and diagnostics involving user-written types.

## Risks
The helper assumes that a user-provided type on an ADT constructor should be normalized to the ADT def id. If typeck changes how constructor annotations are represented, this rewrite may become wrong.

The `bug!` branch is intentionally strict. New valid user-provided-type contexts must update this helper or avoid calling it.

## Test and Build Signals
Relevant tests include tuple struct and tuple variant constructors with explicit generic arguments, unit variants, associated type paths, casts and type ascriptions that preserve user types, and diagnostics that print user-provided generic arguments.

Build signals include changes to `UserTypeKind`, `CanonicalUserType`, or def kinds that can appear for constructors and ADTs.
