# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/debug.h

## Purpose

`debug.h` defines debug and non-debug handle tracking macros for Cygwin internals. In normal builds, most macros collapse to no-ops or direct `CloseHandle`; in debug builds, they record, verify, modify, and close Windows handles with source-location metadata.

## Important APIs and Data Structures

- `being_debugged()` wraps `IsDebuggerPresent()`.
- Non-debug macros include `ForceCloseHandle*`, `ModifyHandle`, `ProtectHandle*`, `VerifyHandle`, `setclexec`, and `debug_fixup_after_fork_exec()` as no-ops or direct close calls.
- Debug builds redefine `CloseHandle()` and force-close helpers to call `close_handle()` with function, line, handle expression, and force flag.
- Debug functions include `add_handle()`, `verify_handle()`, `close_handle()`, `console_printf()`, `cygbench()`, `modify_handle()`, `setclexec()`, and `debug_fixup_after_fork_exec()`.
- `handle_list` records handle, name, source function, line, inheritance flag, owning PID, and next pointer.

## Control Flow

In debug builds, handle creation code calls `ProtectHandle*()` to add entries to the tracking list. Close paths route through the macro-redefined `CloseHandle()` or `ForceCloseHandle*()`, which remove or force-close entries with source diagnostics. Verification and modification calls check handle state or update inheritance metadata. In non-debug builds, the same call sites compile away to minimal operations.

## Dependencies

The header depends on Windows `HANDLE`, `DWORD`, and `IsDebuggerPresent`, Cygwin `small_printf` for non-debug `console_printf`, and `DEBUGGING`/`NO_DEBUG_DEFINES` build macros.

## Integration Points

It integrates with nearly every subsystem that owns Windows handles: process, fd, signal, tty, cygserver, and fork/exec code. Under `DEBUGGING`, `cygheap_debug` in `cygheap.h` stores handle-list state.

## Risks

Macro redefinition of `CloseHandle` can surprise code that needs the raw Win32 API; `NO_DEBUG_DEFINES` must be used carefully. Handle tracking must stay synchronized across fork/exec fixups to avoid false leak reports or missed leaks. Non-debug no-ops mean debug-only code must not carry functional behavior required in release builds.

## Test and Build Signals

Build signals include successful compilation with and without `DEBUGGING`, and with `NO_DEBUG_DEFINES` where raw `CloseHandle` is needed. Runtime signals include useful handle leak diagnostics, no false verification failures during fork/exec, and unchanged release-build handle behavior.
