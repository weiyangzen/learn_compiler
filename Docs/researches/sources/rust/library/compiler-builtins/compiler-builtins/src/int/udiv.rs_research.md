# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/int/udiv.rs

## Purpose
Defines unsigned division, remainder, and combined division/remainder compiler builtins over the specialized division backend.

## Important APIs/Data Structures
Re-exports `specialized_div_rem` internals according to `unstable-public-internals`. Public symbols include `__udivsi3`, `__umodsi3`, `__udivmodsi4`, AVR-specific `__udivmodqi4` and `__udivmodhi4`, `__udivdi3`, `__umoddi3`, `__udivmoddi4`, `__udivti3`, `__umodti3`, and `__udivmodti4`.

## Control Flow
Simple division and modulo functions call `u32_div_rem`, `u64_div_rem`, or `u128_div_rem` and select quotient or remainder. Combined functions compute both and store the remainder if the ABI supplies a mutable pointer, with AVR using packed return values.

## Dependencies
Depends on `specialized_div_rem`, `intrinsics!`, ARM AEABI alias attributes, optimized-C shims, AVR inline assembly for small divmod, and SPARC-specific delegation for 128-bit division.

## Integration Points
This is the public unsigned integer division ABI layer for the Rust implementation of compiler-builtins. Signed division wrappers in `sdiv.rs` call into these functions.

## Risks
Combined divmod signatures differ by target. Optional remainder pointer handling must not store through `None`. Division by zero behavior is delegated to the backend `zero_div_fn`.

## Test/Build Signals
Tests should cover quotient/remainder consistency for all widths, optional remainder storage, AVR packed ABI, SPARC 128-bit path, ARM aliases, and random comparisons to native arithmetic.
