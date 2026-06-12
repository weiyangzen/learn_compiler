# Research: sources/valgrind/memcheck/tests/x86/pushfpopf_c.c

## Purpose
This C driver feeds an uninitialised argument into the assembly `pushf`/`popf` regression test.

## Important APIs and Data Structures
It declares external `int fooble(int, int)` implemented in `pushfpopf_s.S`. Local `arr[1]` is intentionally left uninitialised and passed as the second argument.

## Control Flow
`main` initialises `arr[0]`, leaves `arr[1]` undefined, calls `fooble(arr[0], arr[1])`, prints the result, and exits.

## Dependencies
It depends on the companion assembly object and libc `printf`.

## Integration Points
`Makefile.am` builds target `pushfpopf` from this C file plus `pushfpopf_s.S`. The pair tests Memcheck's handling of undefined flags saved and restored through the stack.

## Risks
Compiler warnings must be suppressed because the uninitialised argument is intentional. Without the assembly companion, this file has no meaningful test behavior.

## Test/Build Signals
Passing output includes `fooble: result is ...` and expected Memcheck complaints around undefined flag use.
