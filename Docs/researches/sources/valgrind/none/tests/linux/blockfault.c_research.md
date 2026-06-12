# Research: sources/valgrind/none/tests/linux/blockfault.c

## Purpose
This file is a Linux signal and memory-fault regression test. It verifies the behavior of a blocked synchronous fault signal by installing a `SIGSEGV` handler, blocking all signals, and then writing through an unmapped address. The comment states the expected semantic point: blocking a fault such as `SIGSEGV` should not defer normal fault handling, and should behave like the default handler.

## Important APIs/data structures
The test uses `get_unmapped_page()` from `tests/sys_mman.h` to obtain an invalid address, `struct sigaction` with `SA_SIGINFO` to define a three-argument handler, and `sigset_t` plus `sigfillset()`/`sigprocmask()` to block signals. The handler reads `siginfo_t` fields `si_signo`, `si_code`, and `si_addr` and prints them before exiting.

## Control flow
`main()` obtains an unmapped page pointer, installs `handler` for `SIGSEGV`, fills a signal mask, blocks the mask, and performs a volatile store to the unmapped page. If the handler runs, it prints signal metadata and exits. If the block behaves like a default action, the process terminates from the fault path instead of returning normally.

## Dependencies
The file depends on libc signal and I/O APIs plus the local `tests/sys_mman.h` mapping helper. It is Linux-specific in purpose because it targets POSIX signal delivery around `SIGSEGV`.

## Integration points
The test exercises Valgrind's signal emulation and fault delivery path. It is likely paired with expected stderr/stdout files in the test harness, but this source itself defines the observable behavior through the fault and optional handler print.

## Risks
The test intentionally dereferences invalid memory, so direct execution should fault. Output details such as `si_code` and fault address formatting may vary by architecture or runtime wrapper.

## Test/build signals
Successful build requires the local `tests/sys_mman.h` include to provide `get_unmapped_page()`. Runtime success is not a normal zero-exit computation; the important signal is that Valgrind handles a blocked synchronous `SIGSEGV` consistently and does not mis-deliver or hang.
