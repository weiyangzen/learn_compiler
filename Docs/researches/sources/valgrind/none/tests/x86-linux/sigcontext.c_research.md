# Research: sources/valgrind/none/tests/x86-linux/sigcontext.c

## Purpose
Checks Linux/x86 signal handlers can modify saved syscall return registers through both SA_SIGINFO ucontext and old-style `struct sigcontext` handler forms.

## Important APIs/Data Structures
`sigaction`, `ucontext_t`, `REG_EAX`, `struct sigcontext`, raw `int $0x80` kill syscalls, and register constraints are central.

## Control Flow
`main` installs SIGUSR1 and SIGUSR2 handlers, invokes `kill(getpid(), sig)` through inline `int $0x80` with seeded registers, each handler verifies EAX is zero and replaces it with a sentinel, and main checks the syscall return value.

## Dependencies
Depends on Linux i386 signal ABI, syscall numbers, and GNU ucontext definitions.

## Integration Points
Integrates with Valgrind signal frame creation/restoration and guest register preservation.

## Risks
Old-style signal handler signatures are nonportable. Register clobber expectations are exact and can be affected by compiler/ABI changes.

## Test/Build Signals
Expected output shows preserved `edx/esi/edi` values and `PASS` lines for both sentinel returns.
