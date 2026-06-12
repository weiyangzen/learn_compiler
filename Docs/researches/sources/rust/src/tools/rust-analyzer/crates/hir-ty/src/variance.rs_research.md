# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/variance.rs

## Purpose

This file implements variance inference for generic type and lifetime parameters in rust-analyzer's `hir-ty` layer. It computes the variance of parameters for functions and ADTs on a per-item basis instead of performing rustc's crate-wide fixpoint computation. The module is explicitly designed around salsa incrementality: the tracked query `variances_of_query` avoids broad crate invalidation, while cycle handling returns provisional bivariant results until a later value is available.

The implementation recognizes special library marker types through struct signature flags. `UnsafeCell<T>` is treated as invariant and `PhantomData<T>` is treated as covariant, which short-circuits the normal structural traversal for those known items.

## Important APIs/Data Structures

- `variances_of(db, def) -> VariancesOf<'_>` is the public crate-facing entry point. It delegates to the tracked query and returns the stored slice view.
- `variances_of_query` is a salsa tracked query returning `StoredVariancesOf`. It is configured with `cycle_fn` and `cycle_initial`.
- `variances_of_cycle_initial` creates a bivariant vector sized to the generic parameter list for cycle recovery.
- `variances_of_cycle_fn` accepts the current provisional value during a cycle.
- `Context<'db>` owns the inference state: the `HirDatabase`, the `Generics` descriptor, and a mutable boxed slice of inferred `Variance`.
- `glb` computes the greatest lower bound of the variance lattice where invariant is most restrictive, bivariant is least restrictive, and mixed covariance/contravariance collapses to invariant.
- Constraint walkers include `add_constraints_from_ty`, `add_constraints_from_args`, `add_constraints_from_invariant_args`, `add_constraints_from_const`, `add_constraints_from_sig`, `add_constraints_from_region`, and `add_constraints_from_mt`.

The type walker operates on the `next_solver` representation: `Ty`, `TyKind`, `GenericArgs`, `GenericArgKind`, `Region`, `RegionKind`, `Const`, and `ConstKind`.

## Control Flow

`variances_of_query` first filters unsupported definitions. Functions and ADTs are analyzed; most other generic definition kinds return an empty variance set. For structs, it checks `StructSignature::of(db, id).flags` and immediately returns special one-parameter variance arrays for `UnsafeCell` and `PhantomData`.

For normal analysis, the query loads `generics(db, def)`, initializes all parameters to `Bivariant`, and runs `Context::solve`. `solve` dispatches by generic definition kind:

- Structs and unions walk their variant field types.
- Enums iterate all enum variants and walk each variant's field types.
- Functions load the callable signature and analyze inputs plus output.

Type traversal accumulates constraints according to Rust variance rules. References constrain the lifetime and then the referent according to mutability; arrays include const length constraints; tuples and slices recurse covariantly; nominal ADTs use the callee definition's own variances and transform the ambient variance; aliases and dyn trait arguments are treated conservatively with invariant arguments in several cases; function pointers make inputs contravariant and output follow the ambient variance.

After structural traversal, `solve` forces const parameters to invariant. It also forces unused function generic parameters from bivariant to invariant because functions may have unused generic parameters.

## Dependencies

The file depends on `hir_def` for IDs, generic definition IDs, variants, struct flags, and struct signatures. It uses `rustc_type_ir::Variance` and `Variance::xform` through `IntoKind`, and `rustc_ast_ir::Mutability` for mutability-sensitive rules. It relies heavily on `crate::next_solver` types for canonical type, region, const, and generic argument representations. It also depends on `crate::generics::{generics, Generics}` and `crate::db::HirDatabase` as the query boundary.

The tests depend on `expect-test`, `itertools`, `syntax`, `test_fixture`, and rust-analyzer test helpers, but those dependencies are test-only within this file.

## Integration Points

The main integration point is the `HirDatabase::variances_of` query used by downstream type logic. Nominal type traversal calls `self.db.variances_of(def_id)`, so variance inference composes across ADTs and may form query cycles for recursive definitions.

The query integrates with `StructSignature` flags to encode lang-item-like special handling for `UnsafeCell` and `PhantomData`. It also consumes `field_types`, `enum_variants`, and `callable_item_signature` from the database, making it sensitive to type lowering and item signatures.

The test helper walks module definitions, calls `db.variances_of(def)`, and formats results against `expect!` snapshots, showing how this module is expected to be exercised through the database rather than by direct construction.

## Risks

The file documents a known architectural risk: per-item inference can encounter salsa query cycles, while the true algorithm is a fixpoint computation. Current cycle handling starts with bivariant values and returns provisional values, which may diverge from rustc behavior in cyclic edge cases.

Alias handling is explicitly marked as possibly incorrect for opaque types. Dyn trait predicates are handled conservatively by making many trait and projection arguments invariant. Unexpected type and region variants call `never!`, so new `TyKind` or `RegionKind` cases added elsewhere may need variance support here to avoid silent omissions or debug assertions.

Invalid generic argument counts can truncate zipped argument/variance pairs, as shown by tests that still produce fallback results. This is pragmatic for IDE resilience but can hide incomplete constraint propagation in erroneous code.

## Test/Build Signals

This file contains an extensive `#[cfg(test)]` module with snapshot tests covering `PhantomData`, `UnsafeCell`, associated consts, associated types, trait object bounds, unused parameters, covariant/contravariant/invariant structs, invalid arg counts, and recursive fixed-point examples. The tests construct fixture databases with `TestDB::with_single_file`, collect relevant definitions from the module, call `db.variances_of`, and compare formatted variance output with `expect-test`.

Build signals include use of salsa tracked query attributes and direct matching over many `TyKind` and `RegionKind` variants. When those enums evolve, compiler exhaustiveness checks and the `never!` paths are the primary indicators that this file needs maintenance.
