# Research: sources/newlib-cygwin/winsup/cygwin/debug.cc

## Purpose

`debug.cc` provides debug-build handle tracking for Cygwin. It records protected handles, detects duplicate registrations, warns about unexpected closes, and fixes inherited-handle state after fork/exec.

## Important APIs/Data Structures

- Only active under `DEBUGGING`.
- `class lock_debug` serializes access with a static `SRWLOCK`.
- Handle-list helpers: `find_handle`, `newh`, `delete_handle`, and `mark_closed`.
- Public debug functions: `verify_handle`, `setclexec`, `modify_handle`, `add_handle`, `debug_fixup_after_fork_exec`, and `close_handle`.
- Data lives in `cygheap->debug.starth` and `cygheap->debug.freeh`.

## Control Flow

`add_handle` checks for cygheap availability, locks the debug list, rejects duplicate registrations, allocates a free `handle_list` entry, records handle metadata and inheritance status, inserts it at the list head, and sets `HANDLE_FLAG_PROTECT_FROM_CLOSE`.

`close_handle` locks the list, calls `mark_closed`, clears `HANDLE_FLAG_PROTECT_FROM_CLOSE`, then calls the real `CloseHandle`. If the close fails it reports and tries to attach a debugger.

`mark_closed` blocks accidental close attempts on protected handles unless forced. When allowed, it warns on mismatched names and removes the handle record.

`debug_fixup_after_fork_exec` removes non-inherited handle records after fork/exec. `setclexec` and `modify_handle` update inheritance metadata. `verify_handle` reports multiple attempts to add the same handle.

## Dependencies

- Debug builds require `cygheap` debug storage and `handle_list`.
- Windows handle APIs: `SetHandleInformation` and `CloseHandle`.
- Diagnostics: `system_printf`, `debug_printf`, and `try_to_debug`.
- `SRWLOCK` for synchronization.

## Integration Points

- Used by Cygwin handle protection macros and debug wrappers around `CloseHandle`.
- Fork/exec debug fixup keeps the tracked handle list consistent with inherited handles.
- Helps diagnose runtime components that close protected handles unexpectedly.

## Risks

- The functionality is compiled out without `DEBUGGING`, so production builds will not catch these mistakes.
- The fixed free list can fill; exhaustion only logs a debug message and leaves a handle untracked.
- Incorrect inheritance metadata can cause `debug_fixup_after_fork_exec` to forget or retain the wrong records.
- Force-closing protected handles bypasses the safety warning path.

## Test/Build Signals

- Debug builds should test add, duplicate add, modify inheritance, close blocked, force close, and fork/exec fixup behavior.
- Production builds should compile with this file effectively empty apart from includes.
- Handle misuse tests should produce clear file/line/name diagnostics.
