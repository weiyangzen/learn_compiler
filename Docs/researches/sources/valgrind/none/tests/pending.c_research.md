# Research: sources/valgrind/none/tests/pending.c

## Purpose

`pending.c` verifies pending-signal behavior under Valgrind. It checks that blocked signals remain pending, that unblocking `SIGUSR1` delivers it before `sigprocmask` returns, and optionally that a still-blocked `SIGHUP` remains pending.

## Important APIs and Data Structures

- Global volatile flags `gotsig` and `early` track handler delivery and premature execution.
- `handler(int sig)` validates the delivered signal and updates `gotsig`.
- Signal APIs include `sigfillset`, `sigemptyset`, `sigaddset`, `sigprocmask`, `signal`, `kill`, and optionally `sigwaitinfo`.
- `HAVE_SIGWAITINFO` from `config.h` gates the final pending-SIGHUP check.

## Control Flow

`main` blocks all signals, installs handlers for `SIGUSR1` and `SIGHUP`, sends both signals to itself, sleeps, and verifies no handler ran early. It clears `early`, unblocks only `SIGUSR1`, then requires the handler to have run before continuing. If `sigwaitinfo` is available, it waits for and validates the still-pending `SIGHUP`.

## Dependencies

The test depends on POSIX signals, `kill(getpid(), ...)`, `sleep`, and Valgrind/configure detection for `HAVE_SIGWAITINFO`. It assumes normal pending-signal semantics for blocked standard signals.

## Integration Points

This file integrates with Valgrind's generic none-tool tests for signal-mask emulation, syscall completion ordering, and pending signal queues. It is sensitive to Valgrind's delivery point around `sigprocmask(SIG_UNBLOCK, ...)`.

## Risks

Signal timing bugs can be nondeterministic, but the test uses blocking to make the expected ordering explicit. Using `signal()` instead of `sigaction()` inherits platform-specific handler semantics. The optional `sigwaitinfo` section is compiled only when available, so coverage varies by platform.

## Test and Build Signals

Expected stdout progresses through numbered messages ending in `OK`. Any early delivery, wrong signal number, missing delivery after unblock, failed `sigwaitinfo`, or wrong pending signal prints a `FAILED:` diagnostic and exits nonzero.
