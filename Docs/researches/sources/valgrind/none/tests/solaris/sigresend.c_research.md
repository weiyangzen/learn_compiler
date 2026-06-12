# Research: sources/valgrind/none/tests/solaris/sigresend.c

## Purpose
Checks that the Solaris `sigresend` syscall applies its mask parameter correctly while delivering a signal.

## Important APIs/Data Structures
`syscall(SYS_sigresend)`, `sigaction`, `SA_SIGINFO`, `SA_RESTART`, `sigset_t`, `sigprocmask`, `sigfillset`, `sigaddset`, `sigismember`, and async `write` are central.

## Control Flow
`main` verifies SIGUSR1 is unblocked, installs a SIGINT handler, constructs a mask that blocks SIGUSR1, invokes `sigresend` for SIGINT with that mask, and then verifies SIGUSR1 remains blocked. The handler also confirms SIGUSR1 is blocked during delivery.

## Dependencies
Depends on Solaris `SYS_sigresend` and signal-mask semantics.

## Integration Points
Integrates with Valgrind syscall wrapping for Solaris signal resend and mask installation.

## Risks
Assertions inside a signal handler can abort without graceful diagnostics. The test is Solaris-specific and not meaningful where `SYS_sigresend` is absent or has different semantics.

## Test/Build Signals
Pass signal is `Signal caught.` followed by exit 0.
