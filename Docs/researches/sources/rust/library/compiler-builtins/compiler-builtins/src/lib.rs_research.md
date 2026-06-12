# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/lib.rs

## Purpose
Acts as the main crate root for compiler-builtins, enabling required unstable features, setting `no_std`/`no_builtins`, and exposing architecture and functional modules.

## Important APIs/Data Structures
Declares crate attributes, imports macros, and publishes modules `float`, `int`, `math`, `mem`, `sync`, `probestack`, plus target-gated modules such as `arm`, `aarch64`, `avr`, `hexagon`, `x86`, and `x86_64`. It also exposes `support` for libm integration depending on feature flags.

## Control Flow
There is no runtime control flow. Compile-time cfgs determine which target modules are included.

## Dependencies
Depends on nightly features, the local `macros` module, libm support through `math`, and many target cfgs/features such as `compiler-builtins`, `f16_enabled`, `f128_enabled`, and `unstable-public-internals`.

## Integration Points
This file is the central integration point for all compiler runtime builtins. Downstream rustc/std builds include it to satisfy LLVM-emitted libcalls.

## Risks
Crate attributes affect the entire build and can introduce recursion if builtins call compiler-generated builtins. Incorrect cfgs can expose target modules on unsupported architectures or omit required symbols.

## Test/Build Signals
A successful compiler-builtins build across target matrix is the main signal. Symbol availability tests should validate module inclusion for each architecture and feature combination.
