# Research: sources/valgrind/none/tests/tls.c

## Purpose
Tests compiler and Valgrind support for `__thread` TLS across static, global, extern, and shared-library variables in multiple threads.

## Important APIs/Data Structures
`__thread` variables, `pthread_create`, `pthread_join`, `nanosleep`, `struct testcase`, and function pointers returning TLS addresses are central.

## Control Flow
When `HAVE_TLS` is defined, main launches two threads for each testcase. Each thread repeatedly increments the pointed-to int and compares it with a local counter; shared non-TLS `race` is the deliberate failure case. Without TLS support, it prints a failure message.

## Dependencies
Depends on `config.h`, pthreads, TLS-capable compiler/runtime, and companion `tls2.c`, `tls_so.c`, and `tls2_so.c` definitions.

## Integration Points
Integrates executable TLS references with TLS exported by shared objects, checking Valgrind thread-local storage handling.

## Risks
Output from the intentional `race` case may interleave. The padding in `struct testcase` hints at ABI/layout sensitivity across pointer sizes.

## Test/Build Signals
Build requires linking companion TLS objects/shared library pieces. Correct TLS cases should not report mismatches; the deliberate race documents non-TLS sharing.
