# Research: sources/valgrind/none/tests/mips32/SignalException.c

## Purpose
This file verifies that integer-overflow exceptions delivered from MIPS arithmetic instructions produce the expected signal and `siginfo_t` code under Valgrind.

## Important APIs/Data Structures
- `struct test` binds a test function to expected `sig` and `si_code` values.
- `curr_test` points at the active test case for the signal handler.
- `escape` is a `jmp_buf` used to return from the signal handler.
- `test1`, `test2`, and `test3` execute overflowing `add` or `sub` instructions.

## Control Flow
`main` installs a `SA_SIGINFO` handler for `SIGFPE`, builds a table of three expected `FPE_INTOVF` tests, and runs each under `sigsetjmp`. The handler checks the signal number and `si_code`, prints `PASS` on success, and escapes with `siglongjmp`. If an instruction does not fault, the test prints a failure line.

## Dependencies
The file depends on POSIX signal APIs, `<setjmp.h>`, GCC inline assembly, and MIPS trapping arithmetic semantics for signed `add` and `sub`. It relies on `FPE_INTOVF` being available through the platform headers.

## Integration Points
`Makefile.am` builds `SignalException` and distributes `SignalException.vgtest` plus `SignalException.stderr.exp`. The file's output goes to stderr, matching its signal/exception diagnostic role.

## Risks
Signal behavior is platform-sensitive, especially under emulation or kernels that report different `si_code` values. The handler depends on `curr_test` being set before the fault. Returning from unexpected signal states can mask failures if the test never reaches the diagnostic branch.

## Test/Build Signals
Expected output is three `PASS` diagnostics on stderr. Build errors point at missing signal constants or assembler issues; runtime failures indicate that Valgrind or the host did not synthesize the expected MIPS integer-overflow signal metadata.
