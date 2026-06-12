# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/src/typekinds.rs

## Purpose

`typekinds.rs` is the ARM generator's central type model. It parses scalar, vector, pointer, custom, and wildcard type strings; converts them into C, Rust, LLVM machine, ACLE, size, and type-kind representations; and provides helpers for vector construction, predicate inference, and limited reinterpretation expressions.

## Important APIs and Data Structures

- `TypeRepr` enumerates output representations: C, Rust, LLVM machine, ACLE notation, size, size literal, type kind, and log2(size in bytes).
- `ToRepr` defines `repr()` plus convenience methods such as `rust_repr()`, `acle_notation_repr()`, and `llvm_machine_repr()`.
- `TypeKindOptions` parses type-kind option filters such as float, signed, unsigned, and polynomial flags.
- `BaseTypeKind` distinguishes float, signed int, unsigned int, bool, and polynomial bases.
- `BaseType` is either `Sized(BaseTypeKind, bits)` or `Unsized(BaseTypeKind)`.
- `VectorTupleSize` supports two-, three-, and four-vector tuples.
- `VectorType` stores base type, lane count, scalability, and optional tuple size.
- `TypeKind` wraps vectors, base types, pointers with `AccessLevel`, custom strings, and wildcards.

## Control Flow

Parsing starts in `TypeKind::from_str()`. Strings wrapped in braces become wildcard types, strings beginning with `*` become pointers with const or mutable access, and other strings are tried as `VectorType`, then `BaseType`, then fallback to `Custom`.

`VectorType::from_str()` recognizes SVE-style scalable names such as `svuint8_t` and fixed-width NEON-style names such as `uint32x4_t`, including tuple suffixes. `sanitise_lanes()` infers or validates lane counts against 128-bit full registers or 64-bit half registers, with special handling for predicates. `VectorType::make_from_base()` builds scalable or fixed vectors from a base type, and scalable bool vectors become SVE predicates.

Representation calls flow through `ToRepr`. Base types map to language-specific prefixes and size suffixes, vector types map to Rust/C names or LLVM machine strings, and pointers emit pointer tokens before the underlying type. `TypeKind::express_reinterpretation_from()` produces identity expressions, signed/unsigned scalable-vector method calls for same-width reinterpretation, or unsafe `transmute_unchecked` for other supported scalable numeric vector conversions.

## Dependencies

The module depends on `crate::context` for result types, `crate::expression::{Expression, FnCall}` for reinterpretation expression construction, `crate::intrinsic::AccessLevel` for pointer mutability, and `crate::wildcards::Wildcard` for wildcard type parsing. It uses `regex` and `LazyLock` for parsers, `serde_with` for string serialization, and `quote`/`proc_macro2` for token emission.

## Integration Points

Nearly every generator module consumes `TypeKind` or `BaseType` to derive names, signatures, predicates, LLVM links, and tests. `wildcards.rs` parses type-related wildcard descriptors into `Wildcard`, while `wildstring.rs` asks `LocalContext` to provide concrete `TypeKind` values and then calls `ToRepr`. `load_store_tests.rs` relies on base size and representation helpers for data buffers, predicates, and expected values.

## Risks

Many helpers assume resolved, sized base types and use `unwrap()` or `unreachable!()` for invalid states. Pointer `Display` omits pointer mutability while `ToTokens` emits it, so callers must choose the correct representation. Lane validation is tied to 128-bit and 64-bit ARM vector register assumptions. Reinterpretation support is intentionally limited to plain scalable non-tuple vectors and may return `None` for fixed vectors, tuples, scalars, or custom types.

## Test and Build Signals

The local test module covers predicate parsing, scalable and fixed vector parsing, tuple vectors, LLVM and ACLE representations, pointer tokens, invalid vector panics, custom fallback, wildcard type parsing, scaled wildcards, and size-in-bytes log2 output. Broader build signals include successful code generation for specs with SVE/NEON names, correct generated pointer signatures, and no panics from unsized or unresolved types during representation.
