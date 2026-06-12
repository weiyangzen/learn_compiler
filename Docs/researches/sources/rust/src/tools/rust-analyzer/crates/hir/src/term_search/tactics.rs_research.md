# Research: sources/rust/src/tools/rust-analyzer/crates/hir/src/term_search/tactics.rs

## Purpose
This file implements the search tactics used by HIR term search. Each tactic expands the lookup table from known expressions/types toward the goal type by trying a specific Rust construction: existing values, constants, constructors, function calls, methods, field access, famous literals, associated static functions, or tuple construction.

## Important APIs/Data Structures
The public-to-module tactic functions are `trivial`, `assoc_const`, `data_constructor`, `free_function`, `impl_method`, `struct_projection`, `famous_types`, `impl_static_method`, and `make_tuple`. They share `TermSearchCtx`, scoped `ScopeDef` sets, mutable `LookupTable`, and optional `should_continue` fuel callbacks. They produce `Expr<'db>` values and insert newly reachable return or constructed types into the lookup table.

## Control Flow
`trivial` seeds locals, consts, statics, and const params, optionally rejecting partially moved or mutably borrowed locals. `assoc_const` scans associated consts on in-scope ADTs. `data_constructor` watches wishlist/goal ADTs and builds struct or enum values if all fields are fillable. `free_function` tries visible, stable, safe free functions with currently supported generic constraints. `impl_method` reacts to newly reached receiver types and builds method-call expressions. `struct_projection` expands fields from newly reached structs. `famous_types` adds `true`, `false`, and `()`. `impl_static_method` tries associated functions without `self`. `make_tuple` builds wanted tuple types from fillable element types.

## Dependencies
The tactics depend on `hir_ty` for database, MIR borrow information, and primitive bool/unit types; `rustc_type_ir` for type constructors; HIR wrappers for ADTs, impls, generic defs, visibility, attrs, and types; `itertools` for Cartesian products/permutations; and `rustc_hash::FxHashSet`.

## Integration Points
`term_search.rs` calls these tactics in a fixed order. `expr.rs` later renders generated `Expr` trees. HIR semantic APIs provide visibility, stability, safety, trait impl lookup, type substitution, autoderef, borrow-check data, and field/parameter types.

## Risks
Many tactics deliberately skip lifetimes, mutable references, raw pointers, unsafe items, unstable items, and many generic forms; this keeps suggestions practical but may miss valid terms. Cartesian products can explode, so fuel and `many_threshold` are essential. Borrow checking is conservative and can suppress locals that might still be usable in nuanced cases.

## Test/Build Signals
No tests are local to this file. Build coverage checks extensive HIR API use. Behavioral coverage should come from term-search consumers that exercise borrow filtering, constructors, methods, tuple generation, and performance/fuel behavior.
