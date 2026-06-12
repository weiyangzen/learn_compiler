# Research: sources/valgrind/memcheck/tests/common/sh-mem-vec128.tmpl.c

## Purpose

`sources/valgrind/memcheck/tests/common/sh-mem-vec128.tmpl.c` is a template for 128-bit memory shadow tests over partially defined or addressable vector loads/stores. The source is 320 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include <assert.h>, #include <stdlib.h>, #include <stdio.h>, #include <string.h>, #include "tests/malloc.h", #include "memcheck/memcheck.h"; macros True, False, CFENCE, N_BYTES, N_EVENTS; functions get_endianness, randomU4, randomU1, self_shadow, get_shadow, make_def, make_undef, make_noaccess; notable calls/client APIs malloc, free, VALGRIND_, read. Source comments identify the intent as: Tests shadow memory correctness for 16-byte/32-byte/etc. vector / loads/stores. Requires vector_copy() and VECTOR_BYTES to be.

## Control Flow

Control flow starts at `main`, allocates memory and then inspects, frees, corrupts, or intentionally misuses it, then uses Valgrind/Memcheck client requests to manipulate shadow state or query diagnostics, then invokes OS or libc syscalls whose parameters Memcheck should validate, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include <assert.h>, #include <stdlib.h>, #include <stdio.h>, #include <string.h>, #include "tests/malloc.h", #include "memcheck/memcheck.h"; compiler inline assembly and target ISA support.

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: allocator behavior and replacement-wrapper metadata must match the expected allocation family and block sizes; syscall errno, structure layout, and platform availability can vary; client-request arguments must describe the same bytes the later diagnostic relies on; compiler, target ISA, and optimization choices can change the exact instruction sequence.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
