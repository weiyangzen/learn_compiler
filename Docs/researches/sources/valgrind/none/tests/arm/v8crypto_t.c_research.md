# Research: sources/valgrind/none/tests/arm/v8crypto_t.c

## Purpose

`v8crypto_t.c` is the Thumb-build counterpart to the ARMv8 crypto instruction test used by Valgrind's 32-bit ARM suite. It exercises AES, SHA-1, SHA-256, and polynomial multiply instructions through inline assembly and emits canonical register/FPSCR traces. Its body mirrors `v8crypto_a.c`; the distinct source name lets the Automake/test harness build and run the same semantic coverage under Thumb instruction encoding.

## Important APIs and Data Structures

- `LaneTy` identifies vector lane interpretations, with `TyNONE` used for crypto instructions and `TyD` used for `vmull.p64`.
- `V128` overlays 16 bytes with 8 halfwords, 4 words, 2 doublewords, 4 floats, or 2 doubles so the same block can feed and capture NEON Q registers.
- `randUChar()` provides deterministic pseudo-random input bytes from a fixed seed.
- `randV128()` populates a vector and rejects non-normal values under F32/F64 interpretations, preserving compatibility with the shared test-generator pattern used by nearby FP/SIMD tests.
- `showV128()` prints vectors in reverse byte order as a fixed-width hexadecimal string.
- `GEN_TWOVEC_TEST` and `GEN_THREEVEC_TEST` expand into noinline test functions for instructions with two or three Q-register participants.
- `DO50` repeats each generated function 50 times, producing a broad deterministic trace from a small instruction list.

## Control Flow

`main()` runs a fixed sequence of generated tests. AES round and mix-column operations run first, followed by SHA-1 choose/hash/schedule operations, SHA-256 hash/schedule operations, and finally `vmull.p64 q13, d14, d15`.

Inside every generated test, a stack `V128` block is initialized, input vector slots are filled, FPSCR is cleared, Q registers are loaded with `vld1.8`, the instruction under test is executed, the relevant Q registers are stored back with `vst1.8`, FPSCR is read, and the instruction string plus captured state is printed. The test intentionally stores both inputs and outputs so expected output can catch unmodified-register and wrong-destination bugs.

## Dependencies

The file depends on C library headers for printing, assertions, memory setup, `memalign` declarations, and `isnormal`, plus the project-local `tests/malloc.h`. It requires GCC-compatible inline assembly, Thumb-capable ARM compilation, and assembler support for the ARMv8 crypto/NEON instruction set. The intended build uses flags comparable to `-march=armv8-a -mfpu=crypto-neon-fp-armv8 -mthumb`.

## Integration Points

This source is part of Valgrind's `none/tests/arm` expected-output tests. Its integration surface is the executable's stdout, not a C API. The Thumb variant gives the decoder and translator a different front-end encoding path while preserving the same semantic instruction set as the ARM variant, which helps isolate encoding-specific bugs from execution-semantic bugs.

## Risks

The file is highly dependent on the compiler preserving inline-assembly constraints and accepting explicit Q-register clobbers in Thumb mode. Crypto instruction availability is toolchain- and target-dependent. The shared random sequence means any inserted test changes all later expected lines. The `vmull.p64` case relies on a documented Q/D aliasing assumption; incorrect register mapping would still compile but test the wrong data.

## Test/Build Signals

The source comment shows generic crypto builds; the Thumb-specific suite build should use the same architecture/FPU requirements with Thumb mode enabled. Pass signals are successful compilation of the crypto mnemonics, exit status `0`, and exact stdout comparison against the Thumb expected output for this test.
