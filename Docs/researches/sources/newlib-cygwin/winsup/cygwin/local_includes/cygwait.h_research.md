# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygwait.h

## Purpose

`cygwait.h` declares Cygwin's signal- and cancellation-aware wait wrapper around Windows wait handles. It standardizes wait result codes, timeout representation, and behavior flags for cancellation, signal handling, SIGCONT handling, and restart semantics.

## Important APIs and Data Structures

- `WAIT_CANCELED` and `WAIT_SIGNALED` define Cygwin-specific wait outcomes above `WAIT_OBJECT_0`.
- `cw_wait_mask` flags include `cw_cancel`, `cw_cancel_self`, `cw_sig`, `cw_sig_eintr`, `cw_sig_cont`, and `cw_sig_restart`.
- `cw_nowait`, `cw_infinite`, and `cw_std_mask` provide common timeout and behavior constants.
- `cygwait(HANDLE, PLARGE_INTEGER, unsigned)` is the core wait API.
- Inline overloads convert millisecond `DWORD` timeouts to negative relative `LARGE_INTEGER` intervals and provide default masks.

## Control Flow

Callers pass a Windows handle or `NULL`, a timeout, and a behavior mask. Millisecond overloads convert finite timeouts to 100-nanosecond negative relative intervals; `INFINITE` maps to a null timeout pointer. The implementation waits while also checking cancellation and signal state according to the selected mask, returning either the Windows wait result or a Cygwin-specific cancellation/signal code.

## Dependencies

The header depends on Windows wait constants, `HANDLE`, `DWORD`, and `LARGE_INTEGER`, plus signal/cancellation machinery implemented elsewhere.

## Integration Points

`cygwait()` is a common integration point for blocking syscalls, thread waits, signal-aware sleeps, cancellation points, and code that needs Cygwin semantics over native Windows waits.

## Risks

Mask selection changes syscall semantics: callers that choose `cw_sig_eintr`, `cw_sig_restart`, or `cw_cancel_self` must handle all corresponding return paths. Timeout conversion must avoid overflow and preserve Windows relative-time conventions. Waiting on `NULL` relies on implementation-specific behavior and should be used only through the intended overload.

## Test and Build Signals

Build signals include successful inclusion wherever Windows wait types are available. Runtime signals include correct finite and infinite timeout behavior, signal interruption/restart behavior, pthread cancellation behavior, SIGCONT handling where requested, and no busy-waiting in no-handle sleeps.
