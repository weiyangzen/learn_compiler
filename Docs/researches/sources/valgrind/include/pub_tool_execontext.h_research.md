# Research: sources/valgrind/include/pub_tool_execontext.h

## Purpose

`pub_tool_execontext.h` declares long-lived execution context snapshots: canonicalized stack traces used for error grouping, origins, suppressions, and later reporting.

## Important APIs and Data Structures

`ExeContext` is opaque. `VgRes` controls comparison resolution with `Vg_LowRes`, `Vg_MedRes`, and `Vg_HighRes`. `VG_(record_ExeContext)` records and interns a stack trace for a thread; `VG_(record_depth_1_ExeContext)` records only the current PC. `VG_(apply_ExeContext)`, `VG_(eq_ExeContext)`, and `VG_(pp_ExeContext)` traverse, compare, and print contexts. `VG_(get_ECU_from_ExeContext)` exposes a nonzero 32-bit unique value with low two bits clear. `VG_(get_ExeContext_epoch)`, `VG_(get_ExeContext_n_ips)`, `VG_(get_ExeContext_from_ECU)`, `VG_(make_depth_1_ExeContext_from_Addr)`, `VG_(make_ExeContext_from_StackTrace)`, `VG_(get_ExeContext_first_fnname)`, and `VG_(null_ExeContext)` provide lookup and construction helpers.

## Control Flow

Tools record an `ExeContext` at the point of interest, store the returned pointer or ECU, and later compare or print it. The core canonicalizes repeated stack traces so identical contexts can be shared. `apply_ExeContext` skips frames below `main` unless configured otherwise.

## Dependencies

It includes `pub_tool_basics.h` for `ThreadId` and address types and `pub_tool_debuginfo.h` for `DiEpoch`. It relies on stack unwinding and debug-info symbolization.

## Integration Points

The error manager uses `ExeContext` for where-annotations and duplicate detection. Stack tracking with ECU in `pub_tool_tooliface.h` can recover depth-1 contexts from ECUs. Debug-info epochs preserve symbolization correctness across mapping changes.

## Risks

Use this only for long-lived traces; short-lived traces should use `VG_(get_StackTrace)`. Wrong `ThreadId` or `first_ip_delta` produces misleading reports. `VG_(get_ExeContext_from_ECU)` is documented as very slow, so it should not be hot-path code. ECU plausibility does not guarantee validity.

## Test and Build Signals

Signals include error deduplication at low, medium, and high resolution, stack traces around generated and non-generated code, depth-1 fallback cases, ECU round-trips, and symbolization across debug-info epoch changes.
