# Research: sources/valgrind/memcheck/tests/atomic_incs.c

## Purpose

`sources/valgrind/memcheck/tests/atomic_incs.c` stress-tests preservation of guest atomic instruction semantics while parent and child processes update shared mapped counters concurrently. The source is 940 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include <stdlib.h>, #include <stdio.h>, #include <string.h>, #include <assert.h>, #include <unistd.h>, #include <sys/wait.h>; macros NNN, IS_8_ALIGNED, IS_16_ALIGNED; data types anonymous struct typedef; functions atomic_add_8bit, atomic_add_16bit, atomic_add_32bit, atomic_add_64bit, atomic_add_128bit, main; notable calls/client APIs mmap, fork, wait. Source comments identify the intent as: This is an example of a program which does atomic memory operations between two processes which share a page. Valgrind 3.4.1 and earlier produce incorrect answers because it does not preserve atomicity of the relevant instructions in the generated code; but the post-DCAS-merge versions of Valgrind do behave correctly. / On ARM, this can be compiled into either ARM or Thumb code, so as to test both A and T encodings of LDREX/STREX et al. Also on ARM, it tests doubleword atomics (LDREXD, STREXD) which I don't think it does on any other platform..

## Control Flow

Control flow starts at `main`, creates parent/child process paths and checks behavior across process boundaries, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include <stdlib.h>, #include <stdio.h>, #include <string.h>, #include <assert.h>, #include <unistd.h>, #include <sys/wait.h>, #include "tests/sys_mman.h", #include "pub_core_basics.h"; Valgrind architecture/OS macros; compiler inline assembly and target ISA support.

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: compiler, target ISA, and optimization choices can change the exact instruction sequence; process/thread scheduling can affect ordering and output stability.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
