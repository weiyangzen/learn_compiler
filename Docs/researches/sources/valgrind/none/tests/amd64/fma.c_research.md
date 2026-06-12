# Research: sources/valgrind/none/tests/amd64/fma.c

## Purpose

This file is a standalone amd64 regression test for Intel/AVX FMA3 instruction semantics under Valgrind. It drives scalar, 128-bit XMM, and 256-bit YMM variants over curated single-precision and double-precision inputs, then compares the hardware-visible result with expected IEEE-754 bit patterns. The test is focused on instruction decoding and emulation accuracy for fused multiply-add/subtract forms, including NaN propagation, infinities, signed zero-sensitive cases, overflow, underflow, cancellation, and subnormal results.

## Important APIs/Data Structures

- `N` is fixed at 64, giving each floating-point test table enough room for curated cases while still allowing aligned vector chunks of 2, 4, and 8 lanes.
- `struct float_test` and `struct double_test` hold `x`, `y`, `z`, `expected`, and `res` arrays. Both global instances are aligned to 32 bytes for `vmovaps` and `vmovapd` YMM operations.
- `testf(float x, float y)` and `test(double x, double y)` compare raw representations via `memcpy` and `memcmp`. Quiet-NaN-like expected values are treated as class matches rather than exact payload matches.
- `test_fmaf()` covers float scalar `ss`, packed `ps` XMM, and packed `ps` YMM instruction forms.
- `test_fma()` mirrors the float flow for double scalar `sd`, packed `pd` XMM, and packed `pd` YMM forms.
- `main()` initializes special values and populates expected tables using `TEST_F` and `TEST` macros before running the float and double suites.

## Control Flow

`main()` creates positive zero, NaN, plus infinity, and minus infinity using C floating-point operations, then fills `ft` with float cases. `test_fmaf()` runs all float instruction groups and ORs mismatch bits into an aggregate result. It then fills `dt` with double cases and calls `test_fma()`. If no mismatch is seen, it prints `Testing successful`; otherwise individual failure messages identify the instruction group and table index.

Within each test function, the code repeatedly mutates the sign of the `z` array to reuse the same expected table across add/subtract and negative add/subtract instruction families. Scalar tests exercise register and memory operand forms for `vfmadd132/213/231`, `vfmsub132/213/231`, `vfnmadd132/213/231`, and `vfnmsub132/213/231`. Packed tests perform explicit loads into fixed XMM/YMM registers, execute the instruction, store the result into `res`, and compare every lane. Alternating-lane `vfmaddsub` and `vfmsubadd` forms are tested by flipping odd `z` lanes before the relevant loops.

## Dependencies

The source uses only standard C headers `stdio.h` and `string.h` plus GCC/Clang extensions: inline assembly, `__volatile__`, 32-byte alignment attributes, hexadecimal floating constants, and explicit vector register clobbers. It depends on an assembler and CPU/toolchain configuration that accepts AVX FMA3 mnemonics and YMM registers. The test itself does not include any Valgrind headers; it integrates with Valgrind's test harness as a native executable whose stdout is compared externally.

## Integration Points

The observable contract is stdout plus process exit status. A successful run emits `Testing successful`, matching the expected-output style used by Valgrind tests. The inline assembly is the integration surface with Valgrind's amd64 decoder and VEX/IR execution path: every mnemonic and operand ordering is deliberately spelled out rather than relying on compiler-generated FMA. The aligned global tables also provide stable memory operands for checking register-vs-memory decoding variants.

## Risks

The test is sensitive to assembler support for FMA3 syntax, target CPU feature availability when run natively, and exact floating-point exception behavior around NaNs and infinities. The NaN comparator intentionally accepts any quiet-NaN-like result, so it validates NaN classification but not payload propagation. Because many groups reuse expected values after sign-flipping `z`, accidental changes to mutation order can create broad false failures. The fixed inline register choices mean ABI, compiler, or sanitizer instrumentation changes could interfere if clobbers are incomplete.

## Test/Build Signals

Compilation must accept AVX/FMA inline assembly and 32-byte-aligned global data. Runtime success is signaled by no `Failure N ...` lines and a final `Testing successful` line. Failures are grouped from `Failure 1` through `Failure 16`, separating scalar, XMM, YMM, add/subtract, negative, and alternating add/subtract coverage. The expected output file listed near this test in the same directory is the likely harness oracle, while the source itself provides the detailed diagnostic payload.
