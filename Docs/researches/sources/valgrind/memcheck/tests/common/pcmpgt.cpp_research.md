# Research: sources/valgrind/memcheck/tests/common/pcmpgt.cpp

## Purpose

`sources/valgrind/memcheck/tests/common/pcmpgt.cpp` tests SIMD packed compare-greater-than definedness propagation with controlled vector shadow bits. The source is 649 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include <signal.h>, #include <string.h>, #include <stdio.h>, #include <stdint.h>, #include <stdlib.h>, #include <math.h>; data types sigaction; functions standalone, cmpGT, set_vbits, string_to_vbits, doit, main; notable calls/client APIs delete, VALGRIND_, sigaction, memcpy. Source comments identify the intent as: https://bugs.kde.org/show_bug.cgi?id=432801 / This function fails when compiled on clang version 10 or greater with -O2..

## Control Flow

Control flow starts at `main`, uses Valgrind/Memcheck client requests to manipulate shadow state or query diagnostics, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include <signal.h>, #include <string.h>, #include <stdio.h>, #include <stdint.h>, #include <stdlib.h>, #include <math.h>, #include <ctype.h>, #include <immintrin.h>; compiler inline assembly and target ISA support.

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: allocator behavior and replacement-wrapper metadata must match the expected allocation family and block sizes; client-request arguments must describe the same bytes the later diagnostic relies on; compiler, target ISA, and optimization choices can change the exact instruction sequence.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
