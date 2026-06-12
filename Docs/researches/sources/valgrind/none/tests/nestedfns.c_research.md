# Research: sources/valgrind/none/tests/nestedfns.c

## Purpose

`nestedfns.c` tests Valgrind execution of GCC nested functions, especially targets where GCC implements nested function calls through stack trampolines or other self-modifying stack code.

## Important APIs and Data Structures

- `call_func(void (*sel)(void))` accepts a function pointer and invokes it.
- `test1()` and `test2()` each declare a nested no-argument function that prints a distinct line.
- `main()` calls both test functions in sequence.
- The only external API used is `printf`.

## Control Flow

`main` calls `test1`, which creates `test1_inner`, passes its address to `call_func`, and prints `Inside test1` when the pointer is invoked. It then repeats the same pattern with `test2_inner` and `Inside test2`.

## Dependencies

The source depends on GNU C nested-function support, so it is not strict ISO C. It also depends on libc `printf`. The behavior of the generated trampoline is compiler- and architecture-dependent.

## Integration Points

The test belongs to Valgrind's generic `none/tests` suite. It exercises Valgrind translation invalidation or self-checking behavior for code generated in stack-like segments, as described in the file comment.

## Risks

Compilers that reject nested functions or use a different implementation may make the test unavailable or reduce its coverage. Hardened systems can block executable stacks, causing failures unrelated to Valgrind translation correctness. Because the test is small, missing one printed line is a strong signal that nested function dispatch failed.

## Test and Build Signals

Build success requires GNU C-compatible compilation. Runtime success is two stdout lines, `Inside test1` and `Inside test2`, with exit status zero. Failures typically appear as compile errors for nested functions, executable-stack/trampoline errors, or crashes during the indirect call.
