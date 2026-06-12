# Research: sources/valgrind/none/tests/amd64/cmpxchg.c

## Purpose

This file tests register-to-register `cmpxchg` behavior for 8-, 16-, 32-, and 64-bit operands. It checks both mismatch and match cases, confirming whether the accumulator receives the destination value or the destination receives the source value.

## Important APIs/Data Structures

- Includes `tests/asm.h` for the `VG_SYM` symbol-name macro used by inline assembly.
- Global `ULong` variables `rax`, `rbx`, `rcx`, and `rdx` provide test inputs.
- Global `ULong` variables `rax_out`, `rbx_out`, and `rcx_out` receive post-instruction register state.
- `main()` contains all test cases and prints the initial and resulting low-width register values.
- `VGP_amd64_darwin` conditionals switch between absolute symbol references and RIP-relative references for Darwin.

## Control Flow

For each operand width, `main()` runs two scenarios. In the first, the accumulator low part differs from the destination, so `cmpxchg` should copy the destination into the accumulator. In the second, the accumulator low part equals the destination, so the destination should receive the source. Each scenario saves caller registers, loads globals into registers, executes `cmpxchg`, stores selected registers back to globals, restores registers, and prints a human-readable expectation plus actual values.

## Dependencies

- Includes `<stdio.h>` and `tests/asm.h`.
- Requires amd64 GNU inline assembly, including `%al/%ax/%eax/%rax` accumulator semantics.
- Uses Darwin-specific assembly addressing guards through `VGP_amd64_darwin`.

## Integration Points

- Integrates as a standalone amd64 instruction-behavior test.
- Exercises Valgrind's amd64 compare-and-exchange translation, accumulator aliasing, destination update, and zero/equality condition behavior.
- Uses stdout text rather than an internal assertion mechanism; expected behavior is conveyed by printed labels.

## Risks

- The test only covers register/register forms, as stated in the file comment; memory and locked forms are outside this file.
- Repeated inline assembly blocks are easy to desynchronize when modifying widths or output masks.
- Correct behavior depends on preserving and restoring `%rax`, `%rbx`, `%rcx`, and `%rdx` around each block.
- The 32-bit form depends on amd64 zero-extension semantics for writes to 32-bit registers.

## Test/Build Signals

- Build signal: successful compilation requires `tests/asm.h` and an amd64 assembler.
- Runtime signal: stdout lists eight scenarios across `bl/cl`, `bx/cx`, `ebx/ecx`, and `rbx/rcx`.
- Failure signal: result text contradicting the expectation comments indicates a `cmpxchg` accumulator or destination update bug.
