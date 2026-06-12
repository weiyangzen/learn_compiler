# Research: sources/rust/compiler/rustc_sanitizers/src/cfi/typeid/itanium_cxx_abi/encode.rs

## Purpose

`encode.rs` encodes Rust types, function signatures, constants, lifetimes, predicates, and definition paths into Itanium C++ ABI-style strings used as LLVM CFI type metadata identifiers. It extends the ABI encoding with vendor types and qualifiers for Rust concepts that do not map directly to C++.

## Important APIs and Data Structures

- `EncodeTyOptions` aliases `TypeIdOptions`, carrying pointer generalization, `repr(C)` generalization, integer normalization, and concrete-self behavior flags.
- `DictKey<'tcx>` keys the Itanium substitution dictionary for repeated types, regions, consts, and existential predicates.
- `TyQ` distinguishes unqualified, const-qualified, and mut-qualified type substitutions.
- `encode_ty` is the central exported encoder for `Ty<'tcx>`.
- Helper encoders include `encode_args`, `encode_const`, `encode_fnsig`, `encode_predicate`, `encode_predicates`, `encode_region`, and `encode_ty_name`.
- `compress`, `to_disambiguator`, and `to_seq_id` implement Itanium/Rust-v0 substitution and disambiguator formatting.

## Control Flow

Encoding is recursive and dictionary-backed. `encode_ty` matches on `TyKind`, emits built-in Itanium codes where compatible, emits vendor extended encodings for Rust-specific types, and calls `compress` after encoding reusable components. User-defined ADTs may use a `#[rustc_cfi_encoding]`-style attribute, `repr(C)` generalization for C ABI compatibility, or Rust-v0-derived vendor names with generic arguments.

Function pointers and function signatures are encoded as `F...E` function types. `encode_fnsig` adjusts `GENERALIZE_REPR_C` based on the signature ABI, transforms return and input types with `TransformTy`, handles variadics with `z`, and uses `v` for empty non-variadic parameter lists.

Constants are encoded as Itanium literal arguments when they are parameters or monomorphic scalar values. Regions are encoded only for erased or rebound regions expected after transformation. Definition names are encoded from reversed def paths, stable crate IDs, crate names, namespace tags, disambiguators, and path component names.

## Dependencies

The encoder depends on `rustc_middle::ty` for type structure, constants, generic arguments, predicates, and folding; `rustc_abi` for external ABI and integer sizing; `rustc_hir` for def-path namespace variants; `rustc_span::DefId`; base-N helpers from `rustc_data_structures`; and `find_attr` for user-defined CFI encodings. It also uses `TransformTy` from the sibling `transform.rs` file.

## Integration Points

`itanium_cxx_abi::typeid_for_fnabi` calls `encode_ty` for return and parameter ABI types. KCFI reuses the same string encoding before hashing. The encoding must stay compatible with LLVM/Clang expectations for cross-language CFI, especially generalized pointers, normalized integers, C ABI signatures, `repr(C)` types, and typeinfo-style names.

## Risks

This file is compatibility-sensitive. A small change in encoding changes CFI identity and can break indirect-call checks across crates or languages. Monomorphic assumptions are enforced with `expect` and `bug!`; unexpected aliases, inference variables, non-erased regions, or unsupported `UnsafeBinder` currently fail. Dictionary compression must be deterministic and must not compress built-in user-provided encodings incorrectly. There is also a suspicious duplicated `compress` call in the `ty::Ref` branch that should be treated cautiously if touched.

## Test and Build Signals

Signals include successful sanitizer crate builds, codegen tests comparing expected CFI metadata strings, cross-language CFI tests against Clang encodings, KCFI hash stability tests, and compiler tests for const generics, closures, trait objects, `repr(C)`, `repr(transparent)`, variadics, pointer generalization, and integer normalization.
