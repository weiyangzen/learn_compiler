# Research: sources/rust/compiler/rustc_target/src/callconv/wasm.rs

## Purpose
Implements WebAssembly C ABI classification intended to match Clang, including trivial aggregate unwrapping, aggregate indirection, integer extension, and special indirect returns for `i128`/`f128`.

## Important APIs/Data Structures
- `unwrap_trivial_aggregate`: casts single-element homogeneous aggregates to their scalar unit when size exactly matches.
- `classify_ret`: extends integers to 32 bits, indirectly returns nontrivial aggregates, and forces `i128`/`f128` scalar returns indirect.
- `classify_arg`: honors non-rustic indirect cases, extends integers to 32 bits, and indirectly passes nontrivial aggregates.
- `compute_abi_info`: entry point.

## Control Flow
Return classification applies extension before aggregate checks. A trivial aggregate is unwrapped if homogeneous aggregate detection yields a unit whose size equals the whole layout, which also filters over-aligned scalars. Arguments skip unsized values and ignored args, then apply layout-required indirection, extension, and aggregate unwrapping/indirection.

## Dependencies
Uses `rustc_abi::{BackendRepr, Float, HasDataLayout, Integer, Primitive, TyAbiInterface}` and shared `ArgAbi`/`FnAbi`.

## Integration Points
Called for `Arch::Wasm32` and `Wasm64`. The implementation is explicitly for C/Clang ABI matching, while inline asm register classes are in `asm/wasm.rs`.

## Risks
The Rust comment notes historical ABI mistakes around wasm direct aggregates elsewhere; this file deliberately follows C ABI behavior. `i128` and `f128` return indirection is a special scalar exception.

## Test/Build Signals
Tests should cover trivial aggregate unwrapping, nontrivial aggregate indirect passing, `i128`/`f128` return indirection, scalar extension, and wasm32/wasm64 consistency.
