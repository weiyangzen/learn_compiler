# Research: sources/valgrind/none/tests/amd64/faultstatus.c

## Purpose

This file checks that fault signal handlers receive expected `siginfo_t` status for selected amd64 faults. It verifies signal number, signal code, and, where applicable, fault address.

## Important APIs/Data Structures

- `struct test` stores a test function pointer, expected signal, expected `si_code`, and optional expected address.
- `cur_test` points at the active test case for the signal handler.
- `sigjmp_buf escape` returns control from the handler to the test loop.
- `BADADDR`, `FILESIZE`, `MAPSIZE`, and `mapping` define fault-test constants and an mmap-backed region, though the listed active test cases only use instruction faults.
- `testsig()`, `testcode()`, and `testaddr()` validate signal details and print failures.
- `handler()` performs validation and escapes via `siglongjmp`.
- `test1()`, `test2()`, and `test3()` trigger `ud2`, `int3`, and `int $0x10`.

## Control Flow

`main()` installs one SA_SIGINFO handler for SIGSEGV, SIGILL, SIGBUS, SIGFPE, and SIGTRAP. It creates, unlinks, truncates, maps, and closes a temporary file to prepare an mmap region. It then iterates over three active tests. For each test, `sigsetjmp` establishes a recovery point, prints the test label, executes the faulting instruction, and expects the handler to validate the signal and jump back. If the instruction does not fault or the handler returns normally, the test prints a failure.

## Dependencies

- Includes `<signal.h>`, `<stdio.h>`, `<stdlib.h>`, `<fcntl.h>`, `<setjmp.h>`, `tests/sys_mman.h`, and `<unistd.h>`.
- Requires POSIX signal, file, mmap, and jump APIs.
- Uses GNU inline assembly labels and faulting amd64 instructions.

## Integration Points

- Standalone signal-status regression test in the amd64 test set.
- Exercises Valgrind's delivery of guest faults into host-visible `siginfo_t` fields.
- The file `faultstatus.disabled` in the same listed group indicates this test may be intentionally disabled by the test suite configuration.

## Risks

- Expected `si_code` values include literal `128` for software interrupt cases, which can vary across kernels or Valgrind signal emulation.
- The mmap setup is broader than the currently active test table; future tests may depend on it and need careful address expectations.
- Signal handling with `siglongjmp` is sensitive to nonlocal-control-flow correctness.
- The external label `test1_ill` must correspond exactly to the `ud2` location for address checking.

## Test/Build Signals

- Build signal: requires POSIX headers and `tests/sys_mman.h`.
- Runtime signal: stderr prints `Test 1:`, `Test 2:`, and `Test 3:` with `PASS` when expected signal status is observed.
- Disabled signal: the adjacent listed `faultstatus.disabled` marker means this source may not run in the normal suite without explicit enabling.
