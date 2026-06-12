# Research: sources/rust/compiler/rustc_sanitizers/src/cfi/typeid/itanium_cxx_abi/transform.rs

## Purpose

`transform.rs` normalizes Rust types and instances before Itanium C++ ABI encoding for CFI/KCFI. Its goal is to make declaration-site type IDs match call-site type IDs after Rust-specific erasure, shims, trait objects, closures, transparent wrappers, pointer generalization, and integer normalization are considered.

## Important APIs and Data Structures

- `TransformTyOptions` aliases `TypeIdOptions`.
- `TransformTy<'tcx>` implements `TypeFolder<TyCtxt<'tcx>>` and tracks a `parents` stack to avoid recursive transparent-wrapper cycles.
- `trait_object_ty` builds a dynamic trait object type from a trait reference, including sorted associated type/const projection predicates from supertraits.
- `transform_instance` rewrites `Instance<'tcx>` values for CFI type-id matching.
- `implemented_method` detects trait-method implementations/defaults/shims and returns the trait reference, trait method ID, and ancestor used for rebasing.
- `default_or_shim` recognizes associated items from normal items and function pointer shims.

## Control Flow

`TransformTy::fold_ty` transforms types during encoding. It can normalize `bool`, `char`, `isize`, and `usize` to Clang-compatible integer types, map `c_void` ADTs to unit, unwrap `repr(transparent)` structs to their non-ZST field, map transparent all-ZST structs to unit, preserve user-defined CFI encodings, generalize pointers/references/function pointers to unit pointers, normalize aliases, and recursively fold supported compound types. Arrays intentionally keep length const types as `usize` so length extraction still works.

`transform_instance` handles CFI-specific call-site equivalence. It rewrites drop glue to use a synthesized `Drop` trait object, transforms virtual calls to trait-object self types without auto traits, adjusts vtable shims to the vtable entry signature, erases concrete self for vtable-safe trait methods, and maps closure-like call methods to the appropriate `Fn`, coroutine, future, iterator, or async-iterator trait object. `USE_CONCRETE_SELF` skips the later concrete-self erasure path.

## Dependencies

The file depends on `rustc_middle::ty` folding, instance, trait, and normalization APIs; `rustc_trait_selection::traits` for supertraits and vtable-safety checks; `rustc_hir` language items and coroutine kinds; `rustc_span::DUMMY_SP`; and `find_attr` for CFI encoding attributes. It shares option definitions with `encode.rs`.

## Integration Points

`itanium_cxx_abi::typeid_for_fnabi` folds ABI types with `TransformTy`, and `typeid_for_instance` calls `transform_instance` before querying `FnAbi`. KCFI relies on this same transformation path before hashing. Codegen depends on these transformations so type IDs attached to functions match type IDs used at indirect call sites.

## Risks

The transformation rules intentionally trade precision for matching after erasure. Drop glue currently allows broad matching across trait-object drops, as noted in the FIXME. Trait-object predicate sorting must remain stable. Transparent-wrapper recursion and pointer generalization are easy to break. Closure/coroutine handling depends on language-item availability and exact trait method shapes. Unsupported or unexpected type kinds call `bug!` or `todo!`, so new type-system features must update this file before sanitizer support is reliable.

## Test and Build Signals

Signals include CFI/KCFI tests for trait object calls, vtable shims, default trait methods, closure and coroutine call methods, drop glue, transparent wrappers, `c_void`, pointer generalization, and normalized integer modes. Successful monomorphic codegen without type-id mismatch traps is the main runtime validation.
