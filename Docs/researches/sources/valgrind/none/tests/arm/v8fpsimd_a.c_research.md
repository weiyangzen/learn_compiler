# Research: sources/valgrind/none/tests/arm/v8fpsimd_a.c

## Purpose

`v8fpsimd_a.c` is an ARM-mode Valgrind test for ARMv8 floating-point and SIMD instructions that were added around ARMv8-A for 32-bit ARM execution. It focuses on conditional/select operations, numeric min/max, directed float-to-int conversions, FP16 conversion encodings, rounding instructions, and vector forms of max/min/convert/round. The program prints deterministic register images and FPSCR values for expected-output comparison.

## Important APIs and Data Structures

- `LaneTy` selects how generated vectors should be treated, especially `TySF`, `TyDF`, `TyS`, and `TyD`.
- `V128` stores a 128-bit NEON register with byte, integer, float, and double views.
- `randUChar()` and `randV128()` generate deterministic input vectors. `randV128()` sometimes clones same-width lanes for single/double precision tests so comparisons and min/max forms see equal operands as well as random ones.
- `showV128()` prints captured vectors in high-byte-first hex.
- `IT_EQ`, `IT_NE`, and `IT_AL` abstract ARM versus Thumb conditional-instruction prefixing. For this ARM-mode variant they expand to empty strings.
- `GEN_TWOVEC_QDS_TEST` and `GEN_THREEVEC_QDS_TEST` generate noinline wrappers for instructions that may mention Q, D, or S registers while loading and storing their containing Q registers.
- `DO50` repeats each instruction wrapper 50 times.

## Control Flow

`main()` executes a long, fixed set of generated wrappers. It starts with scalar `vsel*`, `vmaxnm`, and `vminnm` for F32/F64, then exercises `vcvtn`, `vcvta`, `vcvtp`, and `vcvtm` for signed and unsigned 32-bit integer conversion from F32/F64. It includes disabled FP16 conversion calls guarded by `if (0)`. It then covers conditional and unconditional `vrint*` variants for F32/F64 and vector forms for F32 lanes in D and Q registers.

Each wrapper initializes a `V128 block[]`, clears FPSCR and APSR flags, loads the containing Q registers, executes the instruction string, stores the containing Q registers, reads FPSCR, masks low FPSCR bits with `0xFFFFFFE0`, and prints the instruction plus vector snapshots. Register-number comments in the macro explain how S/D registers map to containing Q registers, which is essential for meaningful setup and capture.

## Dependencies

The source uses standard headers for printing, assertions, `memset`, `memalign` declarations, and `isnormal`, plus `tests/malloc.h`. It requires GCC inline assembly, ARM-mode compilation, NEON/VFP registers, and an assembler accepting ARMv8-A FP/SIMD mnemonics. The compile note shows `-march=armv8-a -mfpu=crypto-neon-fp-armv8 -I../../.. -Wall -g -marm`.

## Integration Points

The file integrates with Valgrind through the `none/tests/arm` harness as an expected-output executable. Its main value is decoder and execution coverage for ARM-mode encodings of instructions that share S/D/Q register files and FPSCR/APSR side effects. It pairs with `v8fpsimd_t.c` to distinguish ARM and Thumb encoding behavior.

## Risks

The biggest risk is incorrect S/D-to-Q mapping in macro arguments; the source comments explicitly call this error-prone and mostly unchecked. The random generator's lane-cloning diagnostic prints are part of stdout and therefore part of the oracle. FP behavior can vary with NaN handling, rounding state, and target hardware semantics. Disabled FP16 tests mean those wrappers compile but do not contribute runtime coverage unless the guards are changed with corresponding expected-output updates.

## Test/Build Signals

Direct build guidance in the source is:

```sh
gcc -o v8fpsimd_a v8fpsimd_a.c -march=armv8-a -mfpu=crypto-neon-fp-armv8 -I../../.. -Wall -g -marm
```

Useful signals are successful assembly of all ARMv8 FP/SIMD mnemonics, exit status `0`, and exact stdout match for the ARM-mode expected output, including FPSCR fields and any deterministic `randV128` lane-clone messages.
