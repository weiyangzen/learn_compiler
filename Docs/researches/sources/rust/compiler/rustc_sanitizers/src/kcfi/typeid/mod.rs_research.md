# Research: sources/rust/compiler/rustc_sanitizers/src/kcfi/typeid/mod.rs

## Purpose

`kcfi/typeid/mod.rs` implements KCFI type metadata identifiers. It reuses the CFI Itanium C++ ABI string encoding, then hashes that string to the 32-bit constant expected by LLVM KCFI.

## Important APIs and Data Structures

- Reexports `TypeIdOptions` and `itanium_cxx_abi` from `crate::cfi::typeid` so CFI and KCFI share options and encoding semantics.
- `typeid_for_fnabi` returns a `u32` KCFI identifier for a `FnAbi`.
- `typeid_for_instance` returns a `u32` KCFI identifier for an `Instance`.
- `XxHash64` from `twox_hash` computes the hash; the low 32 bits of `finish()` are used.
- `InstanceKind::ReifyShim` and `ReifyReason::FnPtr` are special-cased for method/function-pointer reification.

## Control Flow

For a `FnAbi`, the module calls `itanium_cxx_abi::typeid_for_fnabi`, writes the resulting string bytes into an `XxHash64`, and returns `hash.finish() as u32`.

For an `Instance`, it first checks whether the instance is a reify shim for function-pointer conversion. If so, it inserts `TypeIdOptions::USE_CONCRETE_SELF`, because KCFI allows only one type ID per function or method and relies on reification shims for cases where CFI may attach secondary type IDs. It then hashes `itanium_cxx_abi::typeid_for_instance` in the same way.

## Dependencies

The module depends on `rustc_middle::ty` for `Instance`, `InstanceKind`, `ReifyReason`, `Ty`, and `TyCtxt`; `rustc_target::callconv::FnAbi`; `twox_hash`; and the sibling CFI type-id implementation.

## Integration Points

`kcfi/mod.rs` reexports this API to compiler callers. The implementation is tightly integrated with CFI because it treats the CFI string as the canonical semantic identity and only changes the final representation to KCFI's 32-bit hash.

## Risks

Hash truncation to 32 bits is required by KCFI but can collide by design; changes to the underlying Itanium string immediately change all KCFI constants. The reify-shim `USE_CONCRETE_SELF` insertion is specific to KCFI's one-type-ID limitation; removing it can break function-pointer and method-pointer casts. The hash algorithm and byte input must stay aligned with LLVM KCFI expectations.

## Test and Build Signals

Signals include KCFI codegen tests checking emitted 32-bit constants, tests for function items, closures, Fn trait objects, methods used as function pointers, and parity tests proving KCFI hashes the same CFI strings used elsewhere. Build requires the `twox-hash` dependency from the crate manifest.
