# Research: sources/newlib-cygwin/winsup/cygwin/cygwait.cc

## Purpose

`cygwait.cc` centralizes waiting on a Windows handle with optional Cygwin signal handling, pthread cancellation, and relative timeout accounting.

## Important APIs/Data Structures

- `cygwait(HANDLE object, PLARGE_INTEGER timeout, unsigned mask)` is the exported helper.
- `cw_nowait_storage` provides a shared zero-timeout storage object.
- Mask predicates include cancel, self-cancel, signal, EINTR signal, continue signal, and restart signal behavior.
- Per-thread timer state uses `_my_tls.locals.cw_timer` and `_my_tls.locals.cw_timer_inuse`.

## Control Flow

`cygwait` builds a wait array in fixed priority order: the requested object first, then signal-arrival handle if enabled, then pthread cancellation event if enabled and cancellation is active, then a timer if a timeout was supplied.

For timeouts, it creates or reuses an NT notification timer, sets it to the supplied due time, and waits indefinitely on the wait array. If the object wins, the result is returned. If cancellation wins, the result becomes `WAIT_CANCELED`. If the timer wins, the result becomes `WAIT_TIMEOUT`.

If the signal handle wins, the function checks `_my_tls.current_sig`. It may consume `SIGCONT`, call signal handlers, restart the wait, or return `WAIT_SIGNALED` depending on the mask.

After the wait, it queries and cancels the timer. For relative timeouts, it writes remaining time back to the caller, clamping expired timers to zero. If self-cancel was requested and cancellation won, it calls `pthread::static_cancel_self`.

## Dependencies

- Windows wait API: `WaitForMultipleObjects`.
- NT timer API: `NtCreateTimer`, `NtSetTimer`, `NtQueryTimer`, `NtCancelTimer`, and `NtClose`.
- Cygwin signal helper `wait_signal_arrived` and TLS signal state.
- pthread state and cancellation event handling.

## Integration Points

- Used by runtime code that must wait on Windows objects while remaining responsive to POSIX signals and pthread cancellation.
- Reuses a per-thread timer handle to avoid repeated timer creation for common waits.
- Integrates with signal restart/EINTR semantics through the `cw_*` mask flags.

## Risks

- Wait-object ordering is significant; changing it can make cancellation beat the actual object when both are signaled.
- Shared per-thread timer reuse requires `cw_timer_inuse` tracking; recursive waits allocate a local timer.
- Signal handling policy is mask-dependent and easy for callers to misuse.
- Timeout update semantics depend on NT timer `TimeRemaining` behavior for relative negative due times.

## Test/Build Signals

- Tests should cover object signaled, timeout, cancellation, signal restart, signal EINTR, and SIGCONT continuation cases.
- Recursive or nested wait tests should verify local timer fallback and no per-thread timer corruption.
- Build requires constants such as `WAIT_CANCELED` and `WAIT_SIGNALED` from Cygwin wait headers.
