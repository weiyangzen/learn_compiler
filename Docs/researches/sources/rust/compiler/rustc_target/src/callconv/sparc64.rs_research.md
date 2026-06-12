# Research: sources/rust/compiler/rustc_target/src/callconv/sparc64.rs

## Purpose
Implements 64-bit SPARC ABI classification, including doubleword register tracking, floating-point aggregate decomposition, 16-byte alignment padding, return-size thresholds, and Linux ZST behavior.

## Important APIs/Data Structures
- `DoubleWord` and `Word`: describe how each 64-bit chunk maps to `f64`, `f128`, integer words, or pairs of `f32`/integer words.
- `classify`: recursively inspects layouts and marks aligned floating fields.
- `classify_arg`: converts an `ArgAbi` into register prefix casts, indirect passing, scalar extension, and optional `pad_i32`.
- `compute_abi_info`: classifies returns with 32-byte register threshold and arguments with 16-byte register threshold.

## Control Flow
The classifier tracks total doublewords consumed so far to align 16-byte arguments. Non-rustic indirect and too-large aggregates consume one doubleword via pointer. Scalars extend to 64 bits. Small aggregates are recursively analyzed for aligned float fields; resulting register arrays become either a single register cast or prefixed cast with optional `InReg` attributes for mixed `f32` words.

## Dependencies
Uses `rustc_abi` layout primitives, shared `ArgAbi`, `ArgAttribute`, `CastTarget`, `FnAbi`, `Uniform`, and target spec `Os`.

## Integration Points
Called for `Arch::Sparc64`. Linux targets pass ZSTs rather than ignoring them, using `make_indirect_from_ignore`.

## Risks
Comments note GCC and Clang disagreements; this follows Clang/LLVM behavior. F128 alignment cases are subtle. Doubleword accounting affects every subsequent argument.

## Test/Build Signals
Tests should cover aligned/unaligned `f32/f64/f128` fields, packed structs, 16-byte padding, return threshold differences, Linux ZST passing, and large aggregate indirection.
