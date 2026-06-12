# Research: sources/valgrind/none/tests/arm/v8crypto_a.c

## Purpose

`v8crypto_a.c` is a Valgrind `none/tests/arm` executable test for ARMv8 crypto and polynomial multiply instructions in ARM encoding. It drives AES, SHA-1, SHA-256, and `vmull.p64` forms through inline assembly, captures the affected vector registers and FPSCR, and prints deterministic traces for comparison against expected stdout. The `_a` suffix indicates the ARM-mode build variant, matching the file's compile note with `-marm`.

## Important APIs and Data Structures

- `LaneTy` names element interpretations such as `TySF`, `TyDF`, `TyD`, and `TyNONE`; this file mostly uses `TyNONE` except `TyD` for polynomial multiply.
- `V128` is a 128-bit union with byte, halfword, word, doubleword, float, and double views. It is the common storage block for NEON Q-register inputs and outputs.
- `randUChar()` is a deterministic linear-congruential byte generator seeded with `80021`.
- `randV128()` fills a `V128` and rejects values that are not normal if interpreted as all F32 and F64 lanes, reusing a helper shared with related FP-oriented tests.
- `showV128()` prints one vector in high-byte-first hexadecimal order.
- `GEN_TWOVEC_TEST` and `GEN_THREEVEC_TEST` generate noinline functions that load Q registers, execute one instruction string, store Q-register results, read FPSCR, and print a trace.
- `DO50` repeats each generated test 50 times while `ITERS` keeps each function call to one randomized instruction execution.

## Control Flow

`main()` is a linear test driver. It invokes the AES tests first (`aesd`, `aese`, `aesimc`, `aesmc`), then SHA-1 forms (`sha1c`, `sha1h`, `sha1m`, `sha1p`, `sha1su0`, `sha1su1`), then SHA-256 forms (`sha256h2`, `sha256h`, `sha256su0`, `sha256su1`), and finally `vmull.p64 q13, d14, d15`.

Each generated test initializes a local `V128 block[]` with `0x55`, fills the input slots using `randV128()`, clears FPSCR through `vmsr fpscr`, loads one, two, or three Q registers with `vld1.8`, executes the target instruction, stores the potentially changed Q registers with `vst1.8`, reads FPSCR with `vmrs`, and prints the pre/post register images. The polynomial multiply case uses the two-vector generator because the source D registers are the two halves of Q7 while the destination is Q13.

## Dependencies

The file uses standard C headers for printing, assertions, memory initialization, `memalign` declarations, and `isnormal`. It includes the project-local `tests/malloc.h`, although the visible code path does not allocate aligned memory. It requires GCC-style ARM inline assembly, an assembler that understands ARMv8 crypto mnemonics in ARM mode, and compiler flags equivalent to `-march=armv8-a -mfpu=crypto-neon-fp-armv8 -marm`.

## Integration Points

This source integrates with Valgrind's ARM instruction semantics tests through its stdout trace and matching `.vgtest`/`.stdout.exp` harness files in the same directory. It is not a reusable library; its contract is that each instruction produces stable textual evidence of register and FPSCR behavior under native execution and under Valgrind. Register choices intentionally cover low and high Q registers and aliasing between Q and D registers for `vmull.p64`.

## Risks

The test is sensitive to assembler support for ARMv8 crypto extensions on a 32-bit ARM target. The generated functions depend on exact inline-assembly clobbers and hard-coded Q-register names; adding a new instruction with the wrong Q/D mapping can silently produce meaningless traces. The deterministic PRNG makes output stable only while the call order and filtering behavior remain unchanged. The file validates data movement and computed register results, but it does not independently prove cryptographic algorithm correctness beyond expected-output comparison.

## Test/Build Signals

The source comment documents direct builds such as:

```sh
gcc -o v8crypto v8crypto.c -march=armv8-a -mfpu=crypto-neon-fp-armv8
gcc -o v8crypto v8crypto.c -mfpu=crypto-neon-fp-armv8
```

For this `_a` variant, the suite build is expected to add ARM-mode flags. A useful pass signal is successful assembly of all crypto mnemonics, process exit status `0`, and stdout matching `v8crypto_a.stdout.exp` when run through the Valgrind test harness.
