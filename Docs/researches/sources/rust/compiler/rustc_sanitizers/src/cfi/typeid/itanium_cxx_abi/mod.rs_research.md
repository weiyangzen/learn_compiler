# Research: sources/rust/compiler/rustc_sanitizers/src/cfi/typeid/itanium_cxx_abi/mod.rs

## Purpose

`itanium_cxx_abi/mod.rs` is the Itanium C++ ABI backend for CFI type metadata identifiers. It assembles complete `_ZTSF...E` typeinfo-style strings for function ABIs and instances by combining type transformation with recursive type encoding.

## Important APIs and Data Structures

- `typeid_for_fnabi` returns the CFI string for a `FnAbi<'tcx, Ty<'tcx>>`.
- `typeid_for_instance` returns the CFI string for a monomorphic `Instance<'tcx>`.
- Internal modules `encode` and `transform` provide `encode_ty`, `TransformTy`, and `transform_instance`.
- A per-type-id `FxHashMap<DictKey<'tcx>, usize>` acts as the Itanium substitution dictionary.
- `EncodeTyOptions` and `TransformTyOptions` are derived from the public `TypeIdOptions` bitflags.

## Control Flow

`typeid_for_fnabi` starts a mangled name with `_Z`, appends the typeinfo marker `TS`, opens a function type with `F`, initializes the substitution dictionary, and then adjusts encoding options based on the canonical ABI. For `CanonAbi::C`, it enables `GENERALIZE_REPR_C`; otherwise it removes that option. It transforms and encodes the return type, then encodes non-ignored parameters. Non-variadic empty parameter lists use `v`; variadic functions encode fixed arguments and append `z`. The function closes with `E` and appends `.normalized` and `.generalized` suffixes when the corresponding options are enabled.

`typeid_for_instance` asserts that the instance is fully monomorphic, transforms the instance to account for CFI erasure rules, queries `fn_abi_of_instance`, and delegates to `typeid_for_fnabi`.

## Dependencies

This module depends on `rustc_abi::CanonAbi`, `rustc_middle::ty` for `TyCtxt`, `Instance`, type folding, and typing environments, `rustc_target::callconv` for `FnAbi` and `PassMode`, `rustc_data_structures::fx::FxHashMap`, and tracing instrumentation.

## Integration Points

The public `cfi::typeid` module delegates directly here. The `kcfi::typeid` module also reuses this backend and hashes its output. Codegen or sanitizer passes use these strings to attach LLVM CFI type metadata and to perform membership tests.

## Risks

This file defines the top-level shape of the type-id string, so prefix, suffix, ABI option, variadic, ignored-argument, and empty-parameter behavior must match LLVM/Clang expectations. `PassMode::Ignore` handling erases skipped ZST arguments and is tied to current MIR/codegen behavior. `typeid_for_instance` panics on non-monomorphic instances and bugs on ABI query failure, so callers must only pass valid codegen instances.

## Test and Build Signals

Build signals are successful compilation of `rustc_sanitizers`. Functional signals include expected `_ZTSF...E` strings in CFI codegen tests, correct suffixes for normalized/generalized modes, correct behavior for C ABI and variadic functions, and matching CFI metadata for transformed instances and call-site FnABIs.
