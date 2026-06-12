# Research: sources/valgrind/none/tests/arm64/cvtf_imm.c

## Purpose
This ARM64 regression test covers `SCVTF` and `UCVTF` integer-to-floating-point conversions with immediate fixed-point scaling. It checks signed and unsigned conversion from 64-bit and 32-bit integer sources into double-precision and single-precision floating-point destinations.

## Important APIs/Data Structures
- Typedefs `Long`, `ULong`, `Int`, and `UInt` express the signed and unsigned integer widths under test.
- `union U { double d64; float f32[2]; unsigned long long int i64; }` provides an 8-byte scratch block for loading integer inputs and reading back floating-point results.
- `do_scvtf_*` and `do_ucvtf_*` noinline helper functions each execute one specific instruction shape, such as `scvtf d18,x13,#32` or `ucvtf s18,w13,#16`.
- `main(void)` asserts the union size and prints formatted outputs for all helper/value combinations.

## Control Flow
Each helper initializes two `U` slots, stores the input in the first slot, runs inline assembly to load `x13`, execute the conversion into `v18`, and store the result in the second slot. `main` walks sections for double-from-X, double-from-W, single-from-X, and single-from-W, printing a section label followed by six representative input values for each immediate.

## Dependencies
- Standard headers: `<stdio.h>` and `<assert.h>`.
- AArch64 assembler support for fixed-point immediate forms of `scvtf` and `ucvtf`.
- GCC/Clang inline assembly with `memory`, `x13`, and `v18` clobbers.

## Integration Points
The file plugs into Valgrind's ARM64 instruction-emulation coverage. It exercises decoder paths for scalar integer-to-float conversions with immediates `#1`, `#16`, `#32`, and `#64`, and its stdout is suitable for native-versus-Valgrind comparison.

## Risks
- The test relies on exact 8-byte layout for `union U`; the runtime `assert(sizeof(U) == 8)` guards this assumption.
- Literal values such as `0x8000000000000000UL` depend on the target `unsigned long` width and are intended for the AArch64 LP64 environment.
- Floating-point formatting with `%18.12e` is deterministic enough for this test, but changes in rounding mode or host floating-point behavior would affect output.

## Test/Build Signals
Build success means the assembler accepts all `scvtf` and `ucvtf` immediate variants. Runtime success is the complete labeled numeric output stream with no assertion failure, matching native ARM64 execution under Valgrind.
