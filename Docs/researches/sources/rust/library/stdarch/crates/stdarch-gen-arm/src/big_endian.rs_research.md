# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/src/big_endian.rs

## Purpose

`big_endian.rs` provides helper constructors for generating big-endian variants of vector intrinsic bodies. It creates `Expression` values for identifiers, `let` bindings, mutable tuple variables, and `simd_shuffle!` calls that reverse vector lane order before or after the normal intrinsic body.

## Important APIs/Data Structures

- `create_symbol_identifier()` wraps a literal string in a `WildString` and produces an `Expression::Identifier`.
- `create_let_variable()` and `create_mut_let_variable()` produce typed `let` and `let mut` expression nodes.
- `type_has_tuple()` detects tuple vector types by inspecting `TypeKind::Vector`.
- `make_variable_mutable()` emits a raw symbol expression that rebinds an argument as mutable.
- `create_assigned_shuffle_call()` creates `let var: Ty = simd_shuffle!(...)` or per-tuple shuffle assignments.
- `create_shuffle_call()` creates a `simd_shuffle!` expression without assigning it.
- Internal helpers build reverse-index arrays for lane counts 2, 3, 4, 8, and 16; lane count 1 returns `None`.

## Control Flow

The module is called from `Intrinsic::generate_big_endian`. That caller determines when big-endian generation is globally enabled and specifically requested for an intrinsic. For each vector argument, the helper may generate an assigned shuffle expression. Tuple vectors are first rebound as mutable because tuple fields cannot be assigned through immutable parameters. For return values, the caller captures the normal result into `ret_val`, then uses `create_shuffle_call()` to reverse the returned vector or tuple lanes.

`create_shuffle_internal()` is the central branching path. It rejects non-vector types, skips one-lane vectors, computes the reverse index array, and either emits one shuffle for normal vectors or a sequence of field assignments for tuple vectors.

## Dependencies

This file depends on `Expression`, `IdentifierType`, `LetVariant`, `TypeKind`, vector tuple and lane metadata, and `WildStringPart`. It emits raw Rust snippets through `IdentifierType::UnsafeSymbol` for shuffle code, so it also depends on `Expression` tokenization accepting those symbols after build.

## Integration Points

The only visible integration in the listed files is `intrinsic.rs`, which imports these helpers to build `big_endian_compose`. The generated expressions are inserted around the normal intrinsic body while preserving leading static assertions and LLVM declarations. `Expression::requires_unsafe_wrapper` treats `simd_` calls and unsafe symbols as requiring an unsafe wrapper in safe generated functions.

## Risks

The lane reverse table is hard-coded and panics for unsupported lane counts, so adding new vector shapes requires updating this helper. Several helpers intentionally create raw Rust snippets as symbol identifiers, which bypasses structured expression modeling and can fail later during token parsing. Tuple handling emits assignment statements with embedded newlines, so ordering and mutability are important for valid generated code.

## Test/Build Signals

Useful signals are generator output for intrinsics with `auto_big_endian` and `big_endian_inverse`, compilation on big-endian and little-endian target configurations, and codegen checks showing correct lane reversal. This file has no local unit tests; validation is through generated intrinsic builds and any tests that exercise big-endian compose paths.
