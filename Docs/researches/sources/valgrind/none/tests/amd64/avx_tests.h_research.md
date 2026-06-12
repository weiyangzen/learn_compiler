# Research: sources/valgrind/none/tests/amd64/avx_tests.h

## Purpose

`avx_tests.h` is the shared harness for AVX instruction regression sources. It provides aligned vector storage, deterministic input generation, hex-format output helpers, and macros that generate register-form and memory-form inline-assembly tests.

## Important APIs and Data Structures

- Type aliases: `UChar`, `UInt`, `UWord`, and `ULong`.
- `IS_32_ALIGNED(ptr)` validates 32-byte alignment for YMM operations.
- `YMM` is a 32-byte union exposed as bytes and eight 32-bit words.
- `Block` contains four `YMM` values plus one `ULong`, giving the generated tests vector and integer register material.
- `showYMM()` and `showBlock()` print deterministic hex output.
- `randUChar()` and `randBlock()` provide deterministic pseudo-random bytes from a fixed seed.
- `GEN_test_RandM(name, reg_form, mem_form)` generates a noinline `test_<name>()` with register and memory variants.
- `GEN_test_Ronly()` and `GEN_test_Monly()` specialize the generator.
- `DO_N()` and `DO_D()` run generated tests repeatedly, with `N_DEFAULT_ITERS` set to three.

## Control Flow

A generated test allocates a 32-byte-aligned `Block`, randomizes it, prints the register test name and before-state, loads vector lanes into `%ymm7`, `%ymm8`, `%ymm6`, `%ymm9` and an integer into `%r14`, executes the supplied register-form assembly, stores the register state back, and prints the after-state. It then randomizes the same block again, prints the memory-form before-state, sets `%rsi` to the block base, loads the non-memory operands, executes the supplied memory-form assembly, stores outputs, prints after-state, and frees the block.

## Dependencies

The header includes `<stdio.h>`, `<stdlib.h>`, `<assert.h>`, and `tests/malloc.h`. It depends on `memalign32()` returning storage suitable for aligned YMM moves. It also depends on GNU-style inline assembly and AMD64 register naming.

## Integration Points

Instruction test files include this header and supply only assembly snippets. The header defines the register contract for those snippets: register forms may use `%ymm6`, `%ymm7`, `%ymm8`, `%ymm9`, and `%r14`; memory forms may use `(%rsi)` plus selected vector/integer registers; `%ymm0`, `%rax`, and `%rdx` are permitted scratch registers for special cases.

## Risks

- The macro emits large inline assembly blocks; missing clobbers or a mismatch between allowed registers and test snippets can create undefined compiler interactions.
- `showYMM()` asserts 32-byte alignment. Any allocator regression or struct layout change can fail before instruction behavior is tested.
- The deterministic PRNG seed is static across all generated tests in a process, so changing execution order changes subsequent inputs and expected stdout.
- The header has no include guard, so it assumes each test source includes it once.

## Test and Build Signals

Strong signals are successful compilation of all includers and stable printed block dumps. Harness-level failures include alignment assertions, allocator failures, compiler inline-assembly errors, or broad output churn after changing register setup, clobbers, PRNG behavior, or formatting.
