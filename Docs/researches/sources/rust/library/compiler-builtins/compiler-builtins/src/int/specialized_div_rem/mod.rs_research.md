# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/int/specialized_div_rem/mod.rs

## Purpose
Coordinates specialized unsigned division/remainder algorithm selection for 32-, 64-, and 128-bit integers.

## Important APIs/Data Structures
Imports macro modules `norm_shift`, `binary_long`, `delegate`, `trifecta`, and `asymmetric`. Defines `zero_div_fn`, `USE_LZ`, normalization functions, half-division helpers, `u32_div_rem`, `u64_div_rem`, `u128_div_rem`, and architecture-specific inline assembly helpers for x86/x86_64.

## Control Flow
Compile-time cfgs choose algorithms. `u32_div_rem` uses binary long division. `u64_div_rem` may delegate, use binary long, or use x86 asymmetric division. `u128_div_rem` may use trifecta, delegate, or x86_64 asymmetric division. Hardware-size helpers use native `/` and `%` where safe or inline assembly where configured.

## Dependencies
Depends on the macro submodules, `leading_zeros` strategy, target cfgs, inline assembly support, and feature flags such as `arch` and `unstable-public-internals`.

## Integration Points
Re-exported through `int/udiv.rs`, which exposes compiler ABI functions such as `__udivdi3` and `__udivti3`. This module is the core unsigned division backend for generic Rust implementations.

## Risks
Cfg selection must avoid infinite recursion where Rust division lowers back into these same builtins. Inline assembly constraints for x86/x86_64 must match hardware division requirements. Algorithm choice affects both correctness and performance.

## Test/Build Signals
Build matrix should cover x86, x86_64, SPARC, and generic targets with/without `feature = "arch"`. Tests should compare all public division/rem functions against native arithmetic across edge cases and randomized inputs.
