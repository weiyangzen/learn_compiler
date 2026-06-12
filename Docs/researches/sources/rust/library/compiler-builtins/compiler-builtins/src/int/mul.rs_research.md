# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/int/mul.rs

## Purpose
Implements integer multiplication builtins and overflow-reporting multiplication helpers across 32-, 64-, and 128-bit widths.

## Important APIs/Data Structures
Trait `Mul` constructs wide multiplication from half-sized pieces using `DInt`, `HInt`, and `Int`. Trait `UMulo` computes unsigned overflow. The `impl_signed_mulo!` macro creates signed overflow helpers. Public symbols include `__mulsi3`, `__muldi3`, `__multi3`, `__mulosi4`, `__mulodi4`, `__muloti4`, `__rust_i128_mulo`, and `__rust_u128_mulo`.

## Control Flow
Generic multiplication sums partial products while avoiding recursive calls to widening multiplication. RISC-V without `m` and m68k paths can use shift-add multiplication. Overflow functions compute magnitude products, adjust sign, and store an overflow flag.

## Dependencies
Depends on support integer traits and `intrinsics!`. Some symbols use `maybe_use_optimized_c_shim`, ARM AEABI aliases, and Win64 ABI adjustment attributes.

## Integration Points
Provides compiler runtime symbols for multiplication and overflow checks. It is used by integer arithmetic lowering and by Rust-specific 128-bit overflow operations.

## Risks
Avoiding recursive compiler builtin calls is critical. Signed minimum-value cases and overflow detection around sign negation are high-risk. Architecture cfgs must not select hardware multiplication where unavailable.

## Test/Build Signals
Tests should cover low/high partial products, all overflow-reporting widths, signed min/max values, zero, one, negative combinations, RISC-V no-`m` code paths, and ABI aliases.
