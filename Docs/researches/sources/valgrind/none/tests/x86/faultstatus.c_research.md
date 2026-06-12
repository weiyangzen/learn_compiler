# Research: sources/valgrind/none/tests/x86/faultstatus.c

## Purpose
This file checks that synchronous fault signal handlers receive expected signal numbers, `si_code` values, and selected fault addresses. It covers several x86 faulting instructions and their delivery through POSIX `siginfo_t`.

## Important APIs/Data Structures
`struct test` describes one fault case: function pointer, expected signal, expected code, and optional expected address. `cur_test` points at the active case. `escape` is a `sigjmp_buf` used to resume after a fault. `testsig`, `testcode`, and `testaddr` validate handler observations. `handler` performs validation and `siglongjmp`s back to `main`.

## Control Flow
`main` installs one SA_SIGINFO handler for SIGSEGV, SIGILL, SIGBUS, SIGFPE, and SIGTRAP. It creates and maps a temporary file, then iterates a static test table. For each test it sets `cur_test`, establishes a `sigsetjmp` checkpoint, prints the test number, calls the faulting function, and expects control to return through the handler.

## Dependencies
The file depends on POSIX signal, file, mmap, and setjmp APIs plus `tests/asm.h` and `tests/sys_mman.h`. The x86 fault triggers are `ud2`, `int3`, `int $0x10`, `into` after overflow setup, and `bound`.

## Integration Points
This source integrates with Valgrind's signal delivery, guest exception mapping, instruction decoder, and syscall/mmap wrappers. It is less about C computation and more about the externally observable signal contract.

## Risks
The code includes an expected-failure comment for `bound`: Valgrind historically did not implement it and issued SIGILL instead of the native SIGSEGV-style behavior. Signal `si_code` values can vary across kernels or Valgrind ports. The mapped file setup is present but not used by the listed test cases, suggesting the file may have been trimmed from a broader fault-status matrix.

## Test/Build Signals
Successful cases print `PASS` from the handler on stderr and return to the loop. Failure signals include mismatched signal numbers, mismatched `si_code`, wrong `si_addr`, no fault, or a handler returning normally.
