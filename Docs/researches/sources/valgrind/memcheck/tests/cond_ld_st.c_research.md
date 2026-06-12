# Research: sources/valgrind/memcheck/tests/cond_ld_st.c

## Purpose

`sources/valgrind/memcheck/tests/cond_ld_st.c` tests conditional load/store definedness propagation across load and store modes. The source is 648 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include <stdio.h>, #include <stdlib.h>, #include <assert.h>, #include <string.h>, #include "../memcheck.h"; macros False, True; data types anonymous struct typedef; functions make_undef, make_def, do_conditional_load32, do_conditional_store32, setup_test_data, do_test_case, do_test_case_steer, usage; notable calls/client APIs malloc, free, VALGRIND_, read, write. Source comments identify the intent as: A Memcheck test program for conditional loads and stores, as shown in do_conditional_{load,store}32. Program is run twice, once for loads and once for stores, only because each run generates 80 errors, and we want to see them all. Doing both loads and stores in each run runs into the problem that errors are more aggressively commoned up after the 100th, and so some that we want to see aren't shown. Splitting the run into two pieces avoids this. On ARM we hardwire genuine conditional loads and stores to be tested -- which is the real point of this test, since we are sure they will turn into IRLoadG/IRStoreG. On other platforms we make do with whatever gcc gives us for the equivalent C fragment. In both cases Memcheck's results should be identical -- at least in error counts; line numbers unfortunately will differ. Hence there are -arm and -non-arm expected output files. / Returns either | src| or |alt|..

## Control Flow

Control flow starts at `main`, allocates memory and then inspects, frees, corrupts, or intentionally misuses it, then uses Valgrind/Memcheck client requests to manipulate shadow state or query diagnostics, then invokes OS or libc syscalls whose parameters Memcheck should validate, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include <stdio.h>, #include <stdlib.h>, #include <assert.h>, #include <string.h>, #include "../memcheck.h"; compiler inline assembly and target ISA support.

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: allocator behavior and replacement-wrapper metadata must match the expected allocation family and block sizes; syscall errno, structure layout, and platform availability can vary; client-request arguments must describe the same bytes the later diagnostic relies on; compiler, target ISA, and optimization choices can change the exact instruction sequence.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
