# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/mod.rs

## Purpose

This is the central module file for Rust's x86 and x86_64 architecture intrinsics. It defines Intel-compatible SIMD vector and mask types, provides internal transmute helpers between public vector wrappers and compiler SIMD vector types, and reexports the per-feature intrinsic modules.

## Important APIs/Data Structures

The major public types are `__m128i`, `__m128`, `__m128d`, `__m256i`, `__m256`, `__m256d`, `__m512i`, `__m512`, `__m512d`, bf16 vector wrappers `__m128bh`/`__m256bh`/`__m512bh`, and f16 vector wrappers `__m128h`/`__m256h`/`__m512h`. It also defines `bf16` as a transparent `u16` wrapper with `from_bits` and `to_bits`.

Mask and enum aliases include `__mmask64`, `__mmask32`, `__mmask16`, `__mmask8`, `_MM_CMPINT_ENUM`, `_MM_MANTISSA_NORM_ENUM`, `_MM_MANTISSA_SIGN_ENUM`, and `_MM_PERM_ENUM`. The private `as_transmute!` macro generates methods such as `as_i8x16`, `as_i32x4`, and `as_m128i` for internal representation conversion.

## Control Flow

The file is mostly declarative. It first imports helper macros, declares vector types with `types!`, defines mask aliases and conversion methods, then declares each feature module and publicly reexports it with the appropriate stability attribute. There is no runtime control flow in the module body.

## Dependencies

The file depends on `crate::mem::transmute`, the `types!` macro, SIMD vector types from `crate::core_arch::simd`, and helper macros from `macros.rs`. It references many sibling modules, including the listed subset files `rdtsc`, `pclmulqdq`, `rdrand`, `sha`, `gfni`, `rtm`, `kl`, and `movrs`.

## Integration Points

This file is the integration point for the entire x86 `core_arch` surface. Reexports make feature modules visible through `std::arch::x86` and `std::arch::x86_64`. The conversion methods generated here are used pervasively by intrinsic wrappers that call LLVM intrinsics with compiler SIMD vector types while exposing Intel-style wrapper structs to users.

## Risks

Representation and alignment documentation must stay accurate because downstream wrappers rely on bit-preserving `transmute`. Adding or changing module reexports affects public API stability. The module also mixes stable and unstable features, so incorrect stability annotations can expose APIs too early or hide stabilized APIs. The vector type ABI caveats are significant for FFI and function calls.

## Test/Build Signals

This file has no direct runtime tests, but it conditionally imports and reexports `test` support under `#[cfg(test)]`. Build signal comes from all x86 intrinsic modules compiling against the declared vector types and conversion helpers. Public API stability is exercised indirectly by documentation tests in type docs and by every module that imports `crate::core_arch::x86::*`.
