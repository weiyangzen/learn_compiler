# Research: sources/rust/compiler/rustc_type_ir/src/ty_kind.rs

## Purpose

`ty_kind.rs` defines the core type-kind representation for `rustc_type_ir`. It models user and compiler-internal types after HIR lowering, including primitives, ADTs, references, function definitions and pointers, closures, coroutines, aliases, parameters, bound and placeholder variables, inference variables, and error placeholders. It also defines alias metadata, function signature packing, inference variable IDs and values, and small helper wrappers used by visitors/folders/lifters.

## Important APIs and Data Structures

- `AliasTyKind<I>` classifies projection, inherent associated, opaque, and free type aliases and exposes `new_from_def_id`, `descr`, and `def_id`.
- `TyKind<I>` is the central enum. Its helpers include `fn_sig(interner)` for function-like signatures and `is_known_rigid()` for outer-constructor rigidity.
- `AliasTy<I>` carries alias `args` plus an `AliasTyKind`; construction must go through `new_from_args`/`new` so the interner can assert argument compatibility.
- `IntVarValue`, `FloatVarValue`, `TyVid`, `IntVid`, `FloatVid`, and `InferTy` model inference variables and freshened types.
- `TypeAndMut<I>` packages a type with `Mutability` for pointer/reference-like uses.
- `FnSigKind<I>` bit-packs ABI, safety, and C-variadic flags into one byte; `FnSig<I>`, `FnSigTys<I>`, and `FnHeader<I>` split function pointer payloads to keep `TyKind::FnPtr` compact.
- `UnsafeBinderInner<I>` wraps `Binder<I, I::Ty>` so this crate can provide encode/decode and trait impls.
- `CoroutineWitnessTypes<I>` groups coroutine witness types with region assumptions.

## Control Flow

Most runtime control is accessor and conversion logic. Alias construction validates interner-specific argument shape, then exposes projections through `self_ty`, `with_replaced_self_ty`, `trait_def_id`, `trait_ref_and_own_args`, and `trait_ref`. `TyKind::fn_sig` reconstructs a full binder signature from either `FnPtr`'s split representation or instantiated `FnDef` metadata; it deliberately panics for closures to force callers onto closure-argument APIs. `FnSigKind` mutates a local `flags` byte through `set_abi`, `set_safety`, and `set_c_variadic`, then readers unpack the same bit layout. Inference value unification returns unknown/known combinations and panics if conflicting concrete numeric types were not pre-resolved.

## Dependencies

This file depends on `rustc_abi::ExternAbi`, `rustc_ast_ir::Mutability`, `rustc_index::newtype_index!`, `derive_where`, `rustc_type_ir_macros` derive macros, type-fold/visit/lift infrastructure, `UnifyKey`/`UnifyValue`, and the generic `Interner` associated types. Nightly builds additionally derive rustc serialization and stable hashing traits.

## Integration Points

`TyKind` is consumed throughout type checking, trait solving, normalization, MIR, codegen, and diagnostics as the shared type constructor vocabulary. The closure/coroutine variants delegate argument interpretation to `ty_kind/closure.rs`. Visitor, folder, and lifting derives make the definitions participate in crate-wide traversal. `FnPtr`'s split layout is coupled to `Binder<FnSig>::split` and `Binder<FnSigTys>::with`. Alias helpers call interner queries for projection parents and alias argument splitting.

## Risks

Changing enum variants or field order can break stable hashing, serialization, layout-sensitive performance, or compiler assumptions. `FnSigKind` relies on `ExternAbi::as_packed` fitting in six bits and on safety/variadic bits not overlapping. Alias construction bypass would skip compatibility checks. Several helpers panic when used before inference is complete or on the wrong type flavor, so callers must respect phase boundaries. Stable hashing deliberately rejects unresolved inference variables.

## Test and Build Signals

Useful signals include successful `rustc_type_ir` builds with and without the `nightly` feature, derive macro expansion for all type definitions, trait solver/typeck tests involving aliases, closures, coroutines, function pointers, inference variables, and stable-hash/serialization tests in nightly compiler builds. Debug formatting and `fn_sig` behavior are indirectly covered by diagnostics and compiler UI tests.
