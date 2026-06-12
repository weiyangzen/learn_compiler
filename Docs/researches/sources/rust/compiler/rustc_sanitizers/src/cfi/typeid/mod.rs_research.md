# Research: sources/rust/compiler/rustc_sanitizers/src/cfi/typeid/mod.rs

## Purpose

`cfi/typeid/mod.rs` defines the public CFI type-id API and option flags. It delegates actual encoding to the Itanium C++ ABI backend while presenting a small stable interface for callers that need LLVM CFI type metadata identifiers.

## Important APIs and Data Structures

- `TypeIdOptions` is a `bitflags` type with:
  - `GENERALIZE_POINTERS` for Clang-compatible pointer generalization.
  - `GENERALIZE_REPR_C` for C ABI `repr(C)` user-defined type generalization.
  - `NORMALIZE_INTEGERS` for Clang-compatible integer normalization.
  - `USE_CONCRETE_SELF` for instance type IDs that should keep concrete self information.
- `pub mod itanium_cxx_abi` exposes the backend.
- `typeid_for_fnabi` returns a string type ID for a `FnAbi`.
- `typeid_for_instance` returns a string type ID for an `Instance`.

## Control Flow

Both public functions are thin dispatchers. They receive a `TyCtxt`, either a `FnAbi` or `Instance`, and the option flags, then call the same-named function in `itanium_cxx_abi`.

## Dependencies

The file depends on `bitflags`, `rustc_middle::ty::{TyCtxt, Ty, Instance}`, and `rustc_target::callconv::FnAbi`. The backend depends on additional compiler internals, but callers of this module only need the public types and options.

## Integration Points

`cfi/mod.rs` reexports this module's API. `kcfi/typeid/mod.rs` reuses `TypeIdOptions` and `itanium_cxx_abi` so KCFI and CFI share the same semantic type string before KCFI hashing. Codegen paths can request type IDs either from raw ABI information or from a monomorphic instance.

## Risks

Option bits are shared across CFI encoding and type transformation, so adding a bit requires updating both conversion sites in the backend. `USE_CONCRETE_SELF` only affects `typeid_for_instance`; using it with `typeid_for_fnabi` has no intended behavioral effect. API changes here affect both CFI and KCFI callers.

## Test and Build Signals

Signals include successful compilation of CFI and KCFI modules, tests that exercise every option bit, and codegen tests proving `typeid_for_fnabi` and `typeid_for_instance` agree when they should. KCFI tests also indirectly validate this API because they hash the same Itanium backend output.
