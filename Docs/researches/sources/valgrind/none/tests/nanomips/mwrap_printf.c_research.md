# Research: sources/valgrind/none/tests/nanomips/mwrap_printf.c

## Purpose

`mwrap_printf.c` provides a tiny callable wrapper named `mwrap_printf` for nanoMIPS assembly tests that need to print through libc `printf`.

## Important APIs and Data Structures

- The only exported function is `void mwrap_printf()`.
- The function body is inline assembly containing `jal printf`.
- There are no C data structures, parameters, return value handling, or local variables.

## Control Flow

Callers set up the platform ABI argument registers, call `mwrap_printf`, and the wrapper immediately jumps-and-links to `printf`. Control then returns through the normal call chain expected by the assembler tests.

## Dependencies

The file depends on libc's `printf` symbol and an assembler/compiler combination that accepts nanoMIPS inline assembly in C. It assumes caller-prepared printf arguments and does not include `<stdio.h>` because it never calls `printf` as a C expression.

## Integration Points

This wrapper is used by nanoMIPS assembly files such as `load_store.S`, `move.S`, and `pc_instructions.S`. It provides a stable symbol those files can address with `lapc[48]` before `jalrc`.

## Risks

The empty C signature intentionally hides the variadic printf ABI from C type checking. Any change that makes this a normal C call could alter register setup or stack conventions. The wrapper is also architecture-specific; non-nanoMIPS builds or compilers that reject the inline assembly will fail.

## Test and Build Signals

Successful linkage of nanoMIPS tests confirms that `mwrap_printf` and `printf` resolve. Runtime success is visible indirectly through correctly formatted stdout in the associated `.stdout.exp` files. A wrapper or calling-convention problem usually appears as crashes, corrupted output, or missing printed lines across multiple nanoMIPS tests.
