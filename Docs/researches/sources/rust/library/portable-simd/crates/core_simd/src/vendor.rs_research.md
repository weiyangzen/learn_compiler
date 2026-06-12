# Research: sources/rust/library/portable-simd/crates/core_simd/src/vendor.rs

## Purpose
Selects architecture-specific vendor SIMD conversion modules and defines a local `from_transmute!` macro for bidirectional `From` implementations between compatible SIMD wrapper types.

## Important APIs/Data Structures
The main API is the `from_transmute!` macro. It has an `unsafe $a => $b` arm that expands to both conversion directions and an internal `@impl` arm that implements `core::convert::From<$from> for $to` using `core::mem::transmute`. The file also declares target-gated submodules: `x86`, `wasm32`, `arm`, `powerpc`, `loongarch64`, and `hexagon`.

## Control Flow
There is no runtime control flow. Compile-time `cfg` selection decides which vendor module is compiled for the current target, and macro expansion emits direct conversion impls where downstream vendor modules invoke it.

## Dependencies
Depends on target architecture configuration and `core::mem::transmute`. The safety invariant is supplied by the macro caller in the architecture-specific modules, not checked here.

## Integration Points
Provides the architecture dispatch point for conversions between portable SIMD types and platform intrinsic vector types. It is part of `core_simd`'s public surface indirectly through vendor modules that make platform interop ergonomic.

## Risks
The macro uses unconditional `transmute`, so layout, size, alignment, and validity invariants must be proven at each call site. Adding a new target module or conversion without matching lane/element representations would create immediate undefined behavior. Because modules are target-gated, regressions may only appear on affected architectures.

## Test/Build Signals
Build signals are target-specific: compiling for x86, wasm32, ARM, PowerPC, LoongArch64, or Hexagon selects different modules. No direct tests live in this file; failures usually surface as compile errors or interop/layout test failures in architecture-specific CI.
