# Research: sources/valgrind/none/tests/amd64/fma4.c

## Purpose

This file is a standalone amd64 test for AMD FMA4 instruction decoding and execution. Unlike `fma.c`, it does not compute against a compact expected table; instead it prints full before/after register and memory blocks for many FMA4 encodings so Valgrind's harness can compare deterministic textual output. It targets the four-operand FMA4 family across scalar and packed float/double forms, register-only forms, source/destination overlap, and memory-source variants.

## Important APIs/Data Structures

- Type aliases (`UChar`, `UInt`, `UWord`, `ULong`, `Double`, `Float`) keep the rest of the file close to Valgrind style.
- `XMM` is a 16-byte union exposing bytes, four `UInt`s, four floats, or two doubles.
- `YMM` is a 32-byte union exposing bytes, eight `UInt`s, or two `XMM` halves.
- `Block` contains five `YMM` values: `r1`, `r2`, `r3`, `r4`, and `m`. The first four seed YMM registers and the last is addressed through `%r14` as a memory operand.
- `showFloat`, `showDouble`, `showXMM`, `showYMM`, and `showBlock` format normal values as hex bytes and special values as stable class labels.
- `special_values`, `specialFBlock`, and `specialDBlock` create zero, one, infinity, NaN, and denormal inputs with both signs.
- `GEN_test` emits one noinline test function containing the common load, instruction, store, and print sequence.
- `GEN_test_*` macros instantiate concrete FMA4 mnemonic families and operand variants.
- `DO_test` and `DO_tests_xmm` allocate aligned blocks and run each generated test against `ones`, `specialF` or `specialD`, and deterministic random data.

## Control Flow

`main()` calls `init_special_values()` and then runs XMM variants for 20 FMA4 instruction families: `VFMADD*`, `VFMADDSUB*`, `VFMSUBADD*`, `VFMSUB*`, `VFNMADD*`, and `VFNMSUB*` over packed double, packed float, scalar double, and scalar float where applicable. Each `DO_test` allocates a 32-byte-aligned `Block`, initializes it with all-one bytes, special floating values, and pseudo-random bytes, and invokes the generated test function for each input pattern.

Every generated test prints the instruction variant and input name, prints the block before execution, loads `r1` through `r4` into `%ymm7`, `%ymm8`, `%ymm6`, and `%ymm9`, sets `%r14` to the `m` field, executes the selected FMA4 instruction string, stores the four registers back into the block, and prints the block after execution. The 256-bit `DO_tests_ymm` calls are present but commented out, so the active run is limited to the 128-bit variants.

## Dependencies

The file depends on standard headers `stdio.h`, `stdlib.h`, `assert.h`, and `math.h`, plus `tests/malloc.h` for `memalign32`. It requires GCC-compatible inline assembly and an assembler that recognizes AMD FMA4 mnemonics. Runtime execution outside a simulator requires FMA4-capable hardware; under Valgrind the goal is to test whether Valgrind decodes and emulates those instructions. The formatting helpers depend on `fpclassify` and `signbit` to stabilize special-value output.

## Integration Points

The primary integration point is deterministic stdout, especially `fma4.stdout.exp` in the same test area. The test stresses Valgrind's amd64 FMA4 decoder through exact assembly strings embedded in generated functions. `memalign32` connects it to the broader Valgrind test utility layer and ensures `%r14` memory operands can be used safely for 128-bit and potential 256-bit loads. The commented YMM section documents an intended or historically optional expansion path without affecting the active expected output.

## Risks

FMA4 is AMD-specific and no longer broadly available on modern x86-64 CPUs, so native runs can fail on many systems even if the source builds. Output stability depends on the class-based formatting for NaNs, infinities, zeros, and denormals; normal values are printed as raw bytes to avoid locale and rounding drift. The macro-generated surface is large and repetitive, making it easy to add a mnemonic in one width without adding all operand variants. The active test omits the 256-bit calls despite defining them, so YMM FMA4 coverage is present in code but not exercised by default.

## Test/Build Signals

Build success requires `memalign32`, AVX/YMM register assembly support, and FMA4 mnemonic acceptance. Runtime produces a long before/after transcript; there is no internal pass/fail comparison. A useful signal is that every active test prints a named instruction variant followed by `before` and `after` blocks for `ones`, `specialF` or `specialD`, and `rand`. Any illegal-instruction failure, missing output block, or stdout diff against the expected file indicates a decoder, emulation, or environment mismatch.
