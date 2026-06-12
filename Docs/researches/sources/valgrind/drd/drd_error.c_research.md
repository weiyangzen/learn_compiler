# Research: sources/valgrind/drd/drd_error.c

## Purpose
`drd_error.c` defines DRD's error formatting, suppression matching, tracing output, and registration with Valgrind's error manager. It turns internal error records into human-readable or XML diagnostics.

## Important APIs/Data Structures
Public functions include `DRD_(set_show_conflicting_segments)`, `DRD_(trace_msg)`, `DRD_(trace_msg_w_bt)`, and `DRD_(register_error_handlers)`. Internal handlers format `DataRaceErr`, mutex, condition, semaphore, barrier, rwlock, hold-time, generic, invalid-thread, and unimplemented-annotation errors. The extra-info structures are declared in `drd_error.h`.

## Control Flow
Trace functions print either XML or normal user messages. Data race reporting obtains debug descriptions or heap allocation context, prints the current access stack, and optionally asks the thread module to report conflicting segments. The error pretty-printer switches on error kind and emits specialized details plus first-observed synchronization object contexts. Registration wires comparison, printing, extra-size, suppression parsing, suppression matching, and suppression-print callbacks into `VG_(needs_tool_errors)`.

## Dependencies
The file depends on client objects for first-observed context, malloc wrappers for heap address info, mutex metadata, suppression names, bitmap access types, Valgrind debug info, error manager, stack traces, options, and XML/user-message output.

## Integration Points
All DRD subsystems report through `VG_(maybe_record_error)` using the error kinds and info structures defined here and in `drd_error.h`. `drd_main.c` calls `DRD_(register_error_handlers)` during pre-command-line initialization. Public and internal unimplemented annotation paths from `drd_clientreq.c` are formatted here.

## Risks
Each error info structure must have the observing DRD thread ID as its first member because `drd_tool_error_before_pp()` treats extra data that way. `drd_tool_error_update_extra()` must return exactly the size of each extra structure or Valgrind can copy/report corrupted details. Suppression names must stay synchronized with `DrdErrorKind`.

## Test/Build Signals
Regression tests should check plain-text and XML output for representative error kinds, generated suppressions, duplicate suppression behavior, and first-observed context printing. `--show-confl-seg` toggles data-race detail.
