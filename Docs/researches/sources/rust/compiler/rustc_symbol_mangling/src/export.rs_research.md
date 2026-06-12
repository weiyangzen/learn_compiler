# Research: sources/rust/compiler/rustc_symbol_mangling/src/export.rs

## Purpose
This file computes ABI-stable suffix hashes for exportable Rust functions. The suffix is appended to v0-mangled exportable function names so symbols can reflect ABI-relevant signature and type layout properties.

## Important APIs/Data Structures
- Trait `AbiStableHash<'tcx>` abstracts hashing data in a way intended to be stable for ABI decisions.
- `default_hash_impl!` implements the trait for simple scalar types.
- Implementations cover `bool`, `str`, `Symbol`, slices, `Ty<'tcx>`, `ty::FnSig<'tcx>`, `ty::GenericArg<'tcx>`, and `ty::GenericArgKind<'tcx>`.
- `compute_hash_of_export_fn` is the public crate-internal entry point and returns a decimal string representation of a `Hash128`.

## Control Flow
`compute_hash_of_export_fn` asserts the instance is a function or associated function, instantiates and erases bound regions in the function signature, and feeds it into a `StableHasher`. Type hashing supports primitive types, ADTs, tuples of arity zero, and errors; ADTs hash kind flags, repr alignment/integer/packing/C representation, variant and field names, field types, and generic args. Unsupported types are marked unreachable or unimplemented because exportable function ABI hashing currently expects a constrained type set.

## Dependencies
The file depends on `IntegerType`, `StableHasher`, `Hash128`, `DefKind`, rustc middle type APIs, and predefined symbols such as `sym::bool` and `sym::char`.

## Integration Points
`lib.rs` calls this file when `tcx.is_exportable(def_id)` is true, formatting the final exported symbol as `v0_mangle.hash`. The hash integrates type layout details with symbol naming so exportable ABI distinctions are visible to linkers.

## Risks
- Many type kinds are explicitly unsupported; broadening exportable signatures without updating this file can panic.
- Lifetime and const generic arguments are unimplemented in `GenericArgKind` hashing.
- Hashing ADT fields via `tcx.type_of(field.did).instantiate_identity().skip_norm_wip()` assumes identity field types are adequate for ABI stability.
- The output is a decimal `u128` string, so downstream expectations should not assume hexadecimal formatting.

## Test/Build Signals
Signals include rustc symbol-mangling tests for exportable functions, ABI/linking tests that compare exported names, and debug assertions that exported instances are only functions or associated functions.
