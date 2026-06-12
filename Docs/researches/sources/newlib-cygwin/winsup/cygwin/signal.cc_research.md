# Research: sources/newlib-cygwin/winsup/cygwin/signal.cc

## Purpose
This file exposes POSIX signal, sleep, wait-for-signal, and signalfd APIs for the Cygwin DLL. It is the user-facing layer over the lower-level signal dispatch machinery in `sigproc.cc` and thread-local signal state in `cygtls`.

## Important APIs/data structures
- Signal APIs: `signal`, `sigaction`, `sigprocmask`, `sigaddset`, `sigdelset`, `sigismember`, `sigemptyset`, `sigfillset`, `sigsuspend`, `sigpause`, `__xpg_sigpause`, `pause`, `siginterrupt`, `sigqueue`, `sigaltstack`, and `signalfd`.
- Process signalling APIs: `kill`, `killpg`, `raise`, `_pinfo::kill`, and `kill_pgrp`.
- Sleep APIs: `clock_nanosleep`, `nanosleep`, `sleep`, and `usleep`.
- Internal helpers: `sigaction_worker`, `handle_sigprocmask`, `kill0`, and `sigwait_common`.
- Shared state includes `global_sigs`, `_my_tls.sigmask`, `_my_tls.sigwait_mask`, `_my_tls.infodata`, and `_my_tls.altstack`.

## Control flow
Most public functions start by dispatching pending signals or testing cancellation where POSIX semantics require it. `signal` validates the signal, updates `global_sigs`, sets restart behavior, and returns the old handler. `sigaction_worker` performs the full action replacement, blocks immutable signals, applies internal-mask filtering, auto-adds the signal to its own mask unless `SA_NODEFER`, clears pending ignored/default `SIGCHLD` signals, and toggles `PID_NOCLDSTOP`.

`kill` builds a `siginfo_t` and delegates positive pids to `_pinfo::kill` or non-positive pids to `kill_pgrp`. `_pinfo::kill` verifies process existence, handles signal zero, sends through `sig_send`, and supports the negative-signal convention used to follow with `SIGCONT`. `raise` uses `pthread_kill` for threaded processes and process `kill` otherwise.

`clock_nanosleep` validates clock IDs and timespecs, converts absolute or relative waits to NT 100ns units, waits through `cygwait`, and returns POSIX error numbers directly. The other sleep functions wrap it and translate errors to errno as needed.

`sigwait_common` installs a wait mask, dispatches pending signals, waits with `cygwait`, extracts `_my_tls.infodata` when a requested signal arrives, handles timer overrun state, and maps timeout to `EAGAIN`. `signalfd` either updates an existing signalfd fhandler or creates a new `fhandler_signalfd` fd.

## Dependencies
The file depends on `sigproc.cc` interfaces (`sig_send`, `sig_dispatch_pending`, `sig_clear`), process tables (`pinfo`, `winpids`, `myself`), TLS (`cygtls.h`), fhandler/dtable/cygheap infrastructure, `cygwait`, POSIX timer support, clock implementations, pthread cancellation, and signalfd device creation.

## Integration points
This file is the API boundary between libc/POSIX callers and internal signal delivery. It integrates with process groups, controlling terminals, thread masks, the global signal action table, timer signal metadata, signalfd fhandlers, and the wait/dispatch engine in `sigproc.cc`.

## Risks
Signal semantics are subtle around restart flags, ignored signals, `SIGCHLD`, process groups, and thread-directed signals. `sigwait_common` relies on TLS stack state and pending-signal processing order. Sleep timeout conversion must preserve absolute vs relative semantics and not overrun invalid clocks. `sigaltstack` must detect active alternate stack use without relying on handler return. Immutable `SIGKILL`/`SIGSTOP` validation must remain consistent across `signal`, `sigaction`, and `kill`.

## Test/build signals
Tests should cover handler installation, ignored/default signals, `SA_RESTART`, `siginterrupt`, signal masks, `sigsuspend`, `sigwait`, `sigtimedwait`, `sigqueue` values, `kill` and `killpg`, `raise` in threaded and non-threaded cases, `SIGCHLD` with `SA_NOCLDSTOP`, alternate signal stacks, signalfd creation/update, and sleep interruption. Build signals include matching `_NSIG`, signal flag definitions, fhandler signalfd support, and timer/clock APIs.
