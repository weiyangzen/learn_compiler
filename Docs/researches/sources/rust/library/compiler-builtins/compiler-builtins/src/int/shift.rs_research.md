# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/int/shift.rs

## Purpose
Implements arithmetic-left, arithmetic-right, and logical-right shift compiler builtins for 32-, 64-, and 128-bit values.

## Important APIs/Data Structures
Traits `Ashl`, `Ashr`, and `Lshr` implement cross-half shifts using `DInt`, `HInt`, `Int`, and `MinInt`. Public symbols include `__ashlsi3`, `__ashldi3`, `__ashlti3`, `__ashrsi3`, `__ashrdi3`, `__ashrti3`, `__lshrsi3`, `__lshrdi3`, and `__lshrti3`.

## Control Flow
Each trait method checks whether the shift count is at least half the bit width. It then either shifts within halves and combines carry-over bits, or shifts the relevant half into the output while filling with zero or sign bits.

## Dependencies
Depends on support integer traits, `intrinsics!`, and ARM AEABI alias attributes for 64-bit shifts.

## Integration Points
Provides libgcc/compiler-rt shift symbols emitted for integer operations wider than the target's native support.

## Risks
Shift counts at exactly half width and near full width are the main off-by-one hazards. Arithmetic right shift must preserve sign extension for signed types.

## Test/Build Signals
Tests should cover shift counts 0, 1, half-width minus/plus one, full-width minus one, signed negative right shifts, and all exported widths.
