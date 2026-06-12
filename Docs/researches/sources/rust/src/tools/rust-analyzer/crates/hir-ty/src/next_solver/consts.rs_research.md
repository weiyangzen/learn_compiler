# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/consts.rs

## Purpose

This file defines the next-solver constant representation for rust-analyzer. It wraps `rustc_type_ir::ConstKind` in an interned `Const`, provides constructors for all supported const forms, implements folding/visiting/relation/flag traits, and defines const-parameter metadata.

## Important APIs/Data Structures

- `Const<'db>` is a copyable interned handle to `ConstInterned`.
- `ConstKind<'db>` and `UnevaluatedConst<'db>` are rustc-type-ir aliases specialized to `DbInterner`.
- Constructors include `new`, `error`, `new_param`, `new_placeholder`, `new_bound`, `new_valtree`, `new_from_allocation`, and the inherent `Const` constructors for infer, bound, unevaluated, expr, and error consts.
- `ParamConst` stores a `ConstParamId` plus generic parameter index and can recover its type from a `ParamEnv`.
- `ExprConst` is a placeholder expression-const representation.
- Interned slices `Consts` and `StoredConsts` are generated at the bottom of the file.

## Control Flow

`Const::new` transmutes the const kind to the interned `'static` form, computes cached type flags and outer binder information, and interns the result. Accessors transmute the interned value back to the active database lifetime. Constructors wrap common `ConstKind` variants, while `new_from_allocation` delegates concrete byte-to-valtree conversion to `valtree.rs`.

Type visiting dispatches to `visitor.visit_const`; super-visiting recurses into unevaluated, value, expression, and error consts. Folding delegates to the folder's const hook, and super-folding rebuilds the interned const only when the folded kind changes. `ParamConst::find_const_ty_from_env` scans environment clauses for exactly one `ConstArgHasType` matching the parameter index.

## Dependencies

- Depends on `rustc_type_ir` const kinds, bound variables, inference vars, flag computation, folding, visiting, relation, and inherent traits.
- Uses `hir_def::ConstParamId` to identify source-level const parameters.
- Uses next-solver `DbInterner`, `Ty`, `GenericArgs`, `ParamEnv`, clauses, allocation conversion, and interned-slice macros.
- Re-exports `valtree.rs` for value constants and scalar values.

## Integration Points

- MIR lowering creates parameter and unevaluated constants through this API.
- Monomorphization folds `Const` values and substitutes const parameters.
- Trait solving and canonicalization rely on flags, binder depth, visiting, folding, and relation implementations.
- Const evaluation can convert concrete allocations into `ConstKind::Value` through `new_from_allocation`.
- Default constants in `next_solver.rs` include error and all `u8` value consts.

## Risks

- `ParamConst::find_const_ty_from_env` panics if the environment is missing or duplicates `ConstArgHasType`; callers must construct param environments correctly.
- Lifetime transmutation follows the module-wide advisory-lifetime model and assumes immutable interned data.
- `ExprConst` is intentionally skeletal; future expression const support must fill in fields and revisit relation/args behavior.
- `is_trivially_wf` classifies only param, placeholder, and bound consts as trivially well formed; changes to const-kind semantics may require updates.
- Cached flags must match the const kind, so every new constructor path should go through `Const::new`.

## Test/Build Signals

- Const generic tests, MIR lowering of const params, monomorphization tests, and solver canonicalization exercise this file.
- Panics mentioning `cannot find` or duplicate `ConstParamHasTy` point to environment construction errors.
- Folding or relation regressions often surface as trait solver failures or unresolved generic consts.
