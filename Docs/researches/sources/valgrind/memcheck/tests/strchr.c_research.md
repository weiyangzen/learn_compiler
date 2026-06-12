# Research: sources/valgrind/memcheck/tests/strchr.c

## Purpose

`strchr.c` is a focused Memcheck regression test for uninitialised-byte handling in `strchr` and `strrchr`, with comments noting aliasing with `index` and `rindex`. It calls the longer names directly so suppression or report attribution can still prefer the shorter libc aliases.

## Important APIs/Data Structures

- `main(int argc, char **argv)` is the only entry point.
- `s` is a one-byte heap allocation intentionally left uninitialised.
- `a` and `b` receive the results of `strchr(s, '1')` and `strrchr(s, '1')`; they are marked unused to keep the calls while avoiding compiler warnings.

## Control Flow

The program allocates one byte with `malloc(sizeof(char))`, does not write to it, then searches it with `strchr` and `strrchr` for character `'1'`. It returns zero without freeing the allocation, relying on the test harness to observe the Memcheck diagnostics rather than normal program output.

## Dependencies

The file depends only on `<stdlib.h>` and `<string.h>`. The relevant runtime dependency is the platform libc implementation and symbol aliasing between `strchr`/`index` and `strrchr`/`rindex`.

## Integration Points

It is intended to run under Memcheck with expected diagnostics for conditional use of uninitialised data inside libc string search paths. Its comments tie it to similar alias-reporting behavior in `memcmptest`, so expected output or suppressions may mention `index`/`rindex` even though this file calls `strchr`/`strrchr`.

## Risks

The test relies on `malloc` returning an uninitialised byte that is "almost certainly" zero, which is not a portable semantic guarantee outside the test environment. Optimizing compilers could remove result variables if call side effects were not preserved; the current assignments and unused attributes reduce warnings but do not make the results observable. The one-byte allocation is not freed, so leak output must be filtered or accepted by the surrounding test definition.

## Test/Build Signals

The binary should compile as a small C program and exit with status zero. Under Memcheck, the signal is the expected uninitialised-value report attributed through the libc search routine path, not stdout output. Unexpected crashes or missing uninitialised diagnostics would indicate changed libc behavior, compiler optimization, or Memcheck instrumentation differences.
