# Research: sources/valgrind/coregrind/m_execontext.c

## Purpose

This file interns, compares, prints, archives, and retrieves execution contexts: stack backtraces represented as arrays of guest instruction addresses. Error management and origin tracking use these interned contexts to avoid duplicate storage and to make high-resolution equality cheap.

## Important APIs/Data Structures

- `struct _ExeContext` contains a hash-chain link, unique nonzero ECU id, debug-info epoch, number of IPs, and a variable-length `ips[]` array.
- `ec_htab` is a dynamically resized chained hash table whose sizes come from `ec_primes`.
- `ec_next_ecu` starts at 4 and advances by 4 so ECU values are nonzero and plausible for Memcheck origin tracking.
- Public APIs include `VG_(record_ExeContext)`, `VG_(record_depth_1_ExeContext)`, `VG_(make_depth_1_ExeContext_from_Addr)`, `VG_(make_ExeContext_from_StackTrace)`, `VG_(null_ExeContext)`, `VG_(eq_ExeContext)`, `VG_(pp_ExeContext)`, `VG_(apply_ExeContext)`, `VG_(archive_ExeContext_in_range)`, `VG_(get_ExeContext_from_ECU)`, and simple accessors for stack trace, epoch, IP count, ECU, and first function name.

## Control Flow

`init_ExeContext_storage` lazily initializes stats, allocates the first hash table, creates the null execution context from address zero, and asserts it receives ECU 4. Recording a context starts in `record_ExeContext_wrk`, which either captures only the current IP or calls `VG_(get_StackTrace)` up to `VG_(clo_backtrace_size)`. When an outer Valgrind is tracking an inner Valgrind, it can append a separator frame and the inner guest stack.

`record_ExeContext_wrk2` hashes the proposed IP array, searches the bucket for an equal invalid-epoch context, occasionally moves found entries closer to the head, and otherwise allocates a permanent variable-size record, assigns an ECU, links it into the bucket, and resizes the table when stored contexts exceed bucket count. `VG_(eq_ExeContext)` compares two contexts at low, medium, or high resolution: top two frames, top four frames, or pointer identity. `VG_(archive_ExeContext_in_range)` stamps invalid-epoch contexts that refer to archived debug-info ranges.

## Dependencies

- Stack unwinding comes from `pub_core_stacktrace.h`.
- Thread and machine state come from `pub_core_threadstate.h` and `pub_core_machine.h`.
- Debug-info epoch and symbol lookup are used through epoch helpers and `VG_(get_fnname)`.
- Allocation uses `VG_(malloc)`, `VG_(perm_malloc)`, and `VG_(free)`.
- Options such as `VG_(clo_backtrace_size)` and verbosity affect capture depth and diagnostics.

## Integration Points

`m_errormgr.c` uses execution contexts to identify duplicate errors, print stack traces, generate suppressions, and match suppressions. Memcheck and other tools can use ECU ids as compact stable handles. Debug-info archiving integrates through epochs so old contexts can still be symbolized against the right image set after code or debuginfo is archived.

## Risks

High-resolution equality assumes interning is complete and uses pointer identity, so all exact contexts must flow through the interning path. ECU exhaustion after `2^30` contexts is fatal. Hash-table state is global and lazily initialized, so callers must not bypass initialization. `archive_ExeContext_in_range` computes `text_avma + length - 1`, so zero-length ranges would underflow if passed. Low/medium resolution deliberately trade precision for performance and can merge distinct contexts.

## Test/Build Signals

Build signals include successful compilation with variable-length allocation and all stacktrace/debug-info APIs available. Runtime signals include null context ECU 4, increasing stored-context stats, stable pointer reuse for duplicate stack traces, correct hash-table resizing messages at debug level, valid low/medium/high equality behavior, and accurate stack trace printing under `VG_(print_ExeContext_stats)(True)`.
