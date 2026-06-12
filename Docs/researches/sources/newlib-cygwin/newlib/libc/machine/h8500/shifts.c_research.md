# Research: sources/newlib-cygwin/newlib/libc/machine/h8500/shifts.c

## Purpose
Provides H8/500 compiler helper routines for 16-bit and 32-bit arithmetic/logical shifts.

## Important APIs/Data Structures
Exports `__ashrhi3`, `__ashlhi3`, `__lshlhi3`, `__lshrhi3`, `__ashrsi3`, `__ashlsi3`, `__lshlsi3`, and `__lshrsi3`.

## Control Flow
Each helper simply returns the corresponding C shift expression for its signed or unsigned type.

## Dependencies
Depends on the compiler lowering these helpers without recursively requiring the same helper, and on C shift semantics matching target expectations.

## Integration Points
Used by compiler-generated code for shifts not emitted inline on H8/500.

## Risks
Risks include undefined behavior for shift counts outside the type width and arithmetic right-shift behavior for negative signed values being implementation-defined but target-specific.

## Test/Build Signals
Test shift helpers for counts 0, 1, width-1, and representative signed/unsigned values. Avoid or explicitly document out-of-range counts.
