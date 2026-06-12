# Research: sources/newlib-cygwin/winsup/cygwin/window.cc

## Purpose
Creates and manages a hidden Windows message window used for async socket I/O and signal/timer support.

## Important APIs/data structures
Defines global `wininfo NO_COPY winmsg`, static `muto wininfo::_lock`, `wininfo::process`, callback `process_window_events`, `wininfo::winthread`, thread trampoline `winthread`, `wininfo::operator HWND`, and lock/release helpers.

## Control flow
The HWND conversion lazily starts a high-priority `cygthread`; the thread registers `CygwinWndClass`, creates a hidden popup window, releases waiters, and dispatches messages; message handling maps async socket events to `SIGURG` or `SIGIO`.

## Dependencies
Depends on Win32 window APIs, winsock event macros, Cygwin `cygthread`, `muto`, `wininfo`, `perprocess`, `cygtls`, and tracing.

## Integration points
Provides the process-local HWND required by fhandlers and async event paths using Windows message delivery.

## Risks
Lazy creation and lock handoff are concurrency-sensitive, and failure to register or create the hidden window is fatal.

## Test/build signals
Build requires user32/winsock linkage; runtime signals include async socket tests and absence of deadlock on first HWND request.
