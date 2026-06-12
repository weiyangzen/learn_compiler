# Research: sources/valgrind/none/tests/amd64/avx-1.c

## Purpose

`avx-1.c` is a large AMD64 AVX instruction regression driver. It declares many macro-generated tests for VEX-encoded integer, floating-point, move, compare, conversion, shuffle, blend, AES, PCLMUL, mask-move, and test instructions, then runs them from `main()` with deterministic randomized register/memory blocks. Its purpose is to make Valgrind's AMD64 instruction decoder, lifter, flag modeling, and register/memory behavior match hardware for a broad AVX surface.

## Important APIs and Data Structures

- Includes `avx_tests.h`, which supplies the `YMM` and `Block` data model, deterministic pseudo-random initialization, block formatting, and `GEN_test_RandM`, `GEN_test_Ronly`, `GEN_test_Monly`, `DO_D`, and `DO_N`.
- Each `GEN_test_*` invocation creates a noinline `test_<name>()` function containing inline assembly for a register form, memory form, or both.
- Instruction families covered include 128-bit and 256-bit AVX arithmetic, logical, move, conversion, compare, shuffle, permute, insert/extract, round, test, dot-product, AES, PCLMUL, broadcast, and masked move variants.
- The generated tests use fixed scratch/register conventions from the header: `%ymm6`, `%ymm7`, `%ymm8`, `%ymm9`, `%r14`, and `%rsi`, with `%ymm0`, `%rax`, and `%rdx` available for special cases.

## Control Flow

The file is mostly declarative. Each macro call defines a function that allocates a 32-byte-aligned `Block`, fills it with deterministic bytes, prints the test name and before-state, loads selected block lanes into vector or integer registers, executes the instruction form, stores the mutated registers back, and prints the after-state. `main()` then calls `DO_D()` for most generated tests, which runs each function three times, and uses `DO_N()` for a few flag-sensitive `VTEST*` cases that need more iterations.

The order in `main()` is not strictly the same as declaration order. It groups some tricky cases explicitly, including CMPSD/CMPSS/CMPPD/CMPPS immediate variants, and skips two `VCMPPS_256` variants behind `if (0)` comments due to unstable denormal/input behavior.

## Dependencies

The only source-level dependency in this file is `avx_tests.h`. Through that header, the file depends on C standard I/O/allocation/assert support, `tests/malloc.h` for `memalign32()`, GNU C inline assembly, and an AMD64 compiler/assembler that accepts the listed AVX mnemonics and VEX forms.

## Integration Points

The file integrates with the shared AVX test harness in `avx_tests.h`: every declared instruction test relies on the header's block layout, output format, register clobber contract, and `DO_*` execution macros. The path and deterministic stdout-oriented design make it a Valgrind `none/tests/amd64` regression source: build and execution are expected to compare printed before/after register-memory states against recorded expectations outside this source.

## Risks

- The generated tests are highly sensitive to inline assembly constraints and the header's allowed-register contract; using an unlisted register or failing to list a clobber can create compiler-dependent false failures.
- Many tests depend on exact floating-point and compare behavior, including NaNs, denormals, unordered predicates, and exception-status side effects.
- Non-temporal and masked stores can interact with memory ordering and cache behavior, so the deterministic output depends on the harness storing only stable block contents.
- CPU and assembler feature support must match the instruction set. Building or running on a target without required AVX, AES, or PCLMUL support can fail independently of Valgrind correctness.
- The disabled `VCMPPS_256_0xC` and `VCMPPS_256_0x1C` calls show known instability risk for some data patterns.

## Test and Build Signals

Strong signals are successful compilation with AVX-capable assembler flags and deterministic stdout containing paired `<instruction>(reg)` and/or `<instruction>(mem)` before/after blocks. Runtime failures typically appear as illegal-instruction traps, assembler errors for unsupported mnemonics, divergent expected stdout, or changed output around tricky compare, mask, or conversion cases.
