# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/int/leading_zeros.rs

## Purpose
Provides reusable implementations for counting leading zero bits, including a default bisection algorithm and a RISC-V-tuned algorithm.

## Important APIs/Data Structures
Exports `leading_zeros_default<I: Int>` and `leading_zeros_riscv<I: Int>` as public internals when `unstable-public-internals` is enabled, otherwise crate-visible. Both use `crate::support::{CastFrom, Int}`.

## Control Flow
The default implementation starts from the full bit width and conditionally shifts by 32, 16, 8, 4, 2, and 1 bits, subtracting known nonzero ranges. The RISC-V variant is structured to exploit set-if-less-than style code generation and avoid poor branch lowering.

## Dependencies
Depends on integer support traits and cfg-controlled visibility. It avoids lookup tables to reduce embedded code/data footprint.

## Integration Points
Used by division normalization and other integer algorithms that need portable leading-zero counts without recursively calling compiler builtins.

## Risks
The `x == 0` behavior is intentionally compatible with primitive `leading_zeros(0)` even though some ABI functions have nonzero preconditions. Generic bit-width assertions restrict use to supported sizes.

## Test/Build Signals
Tests should cover zero, one, high bit set, all ones, powers of two, and each supported integer width. Codegen checks on RISC-V are useful for validating the intended branch profile.
