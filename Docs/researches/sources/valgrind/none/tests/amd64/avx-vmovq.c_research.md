# Research: sources/valgrind/none/tests/amd64/avx-vmovq.c

## Purpose

`avx-vmovq.c` is a focused AVX regression test for `vmovq` behavior between XMM registers and memory. It isolates low-64-bit movement and high-lane preservation/clearing scenarios that are easy to obscure in the much larger AVX test file.

## Important APIs and Data Structures

- Includes `avx_tests.h` for the generated register/memory test harness.
- Defines `VMOVQ_XMM_to_XMM_LOW_HIGH` with a register form moving `%xmm9` into `%xmm7` and a memory form storing `%xmm8` to `(%rsi)`.
- Defines `VMOVQ_XMM_to_XMM_LOW_LOW_HIGH`, using `%xmm0` as scratch to test a register-to-register chain and a memory-to-register chain.
- `main()` calls `DO_D()` for both generated tests, running each default three iterations.

## Control Flow

The two macro calls expand into noinline test functions. Each function is run from `main()`, first in register form and then in memory form through `GEN_test_RandM`. The harness initializes a `Block`, loads vector registers, executes the `vmovq` sequence, stores the relevant registers or memory back, and prints deterministic before/after state.

## Dependencies

This file depends only on `avx_tests.h` at source level. It indirectly requires `memalign32()`, standard C runtime support used by the harness, GNU inline assembly, and an AMD64 assembler/CPU path that supports AVX `vmovq`.

## Integration Points

The test is intentionally compatible with the shared AVX register contract: `%xmm0` is allowed as scratch, while `%xmm7`, `%xmm8`, `%xmm9`, and memory at `(%rsi)` are controlled by the harness. Its output integrates with the same deterministic stdout comparison model as the other Valgrind AMD64 instruction tests.

## Risks

- `vmovq` has subtle lane semantics: moving 64 bits into an XMM register can affect upper bits differently depending on form, so expected output must distinguish low and high halves.
- The test depends on `%xmm0` scratch behavior being declared in the harness clobbers.
- Any assembler syntax change or incorrect operand ordering would turn the test into a different `vmovq` form.

## Test and Build Signals

Successful signals are compilation with AVX instruction support and stdout for the two named tests over three iterations. Useful failure signals are illegal-instruction traps, assembler rejection of `vmovq`, or output differences in the bytes corresponding to low 64-bit lanes and preserved/cleared upper lanes.
