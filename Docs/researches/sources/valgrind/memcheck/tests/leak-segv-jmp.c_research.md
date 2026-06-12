# Research: sources/valgrind/memcheck/tests/leak-segv-jmp.c

## Purpose
- Memcheck leak-classification regression source for `leak-segv-jmp`, constructing allocation graphs with intentional reachability patterns.
- File type: C test source; approximate size: 520 lines.

## Important APIs/Data Structures
- Headers: `stdio.h`, `stdlib.h`, `unistd.h`, `../memcheck.h`, `leak.h`, `sys/mman.h`, `sys/syscall.h`.
- Functions/entry points: `do_syscall_WRK`, `non_simd_mprotect`, `my_mprotect_none`, `f`, `main`.
- Macros/constants: `_GNU_SOURCE`, `__NR_mprotect`, `RNDPAGEDOWN`.
- Data structures: none visible in the source.
- External APIs exercised: `malloc`, `calloc`, `VALGRIND_*`, `RUNNING_ON_VALGRIND`, `syscall`.

## Control Flow
- `main` drives the test setup, invokes the target libc/kernel operation, checks return values or diagnostics, and exits with testsuite-visible status.
- Notable flow features: iterates over cases or buffers; branches on syscall return values.

## Dependencies
- system/local headers: `stdio.h`, `stdlib.h`, `unistd.h`, `../memcheck.h`, `leak.h`, `sys/mman.h`, `sys/syscall.h`.
- Valgrind public client-request headers/macros.

## Integration Points
- shared Memcheck regression directory.
- shared leak-test allocation graph helpers.
- Integrated as a small executable whose behavior is observed under Memcheck by the testsuite harness.

## Risks
- allocator diagnostics are sensitive to Memcheck wrapper semantics and compiler/runtime changes.

## Test/Build Signals
- compiled as a standalone Memcheck regression executable by the testsuite.
- contains Valgrind client requests or runtime checks.
- emits stderr diagnostics that the harness may compare or filter.
- emits stdout that may be compared against expected output.
- expected-output and `.vgtest` files are intentionally not analyzed for this work item.
