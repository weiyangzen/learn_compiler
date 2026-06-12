# Research: sources/valgrind/helgrind/hg_errors.h

## Purpose
Header declaring Helgrind's error-manager interface and public-internal error recording helpers.

## Important APIs/Data Structures
Declares Valgrind error callbacks `HG_(eq_Error)`, `HG_(before_pp_Error)`, `HG_(pp_Error)`, `HG_(update_extra)`, suppression callbacks, `HG_(get_error_name)`, and extra-suppression hooks. Also declares recorders for race, unlock misuse, pthread API errors, lock-order errors, misc/dubious errors, `HG_(print_access)`, and statistics counters for lock and string table maps.

## Control Flow
The header has no runtime flow. Its declarations define the lifecycle expected by Valgrind: record errors during analysis, update extras before final retention/printing, compare for duplicate suppression, print, and match suppressions.

## Dependencies
Depends on Valgrind types `Error`, `Supp`, `VgRes`, `StackTrace`, `ExeContext`, `Addr`, `SizeT`, plus Helgrind types `Thread`, `Lock`, `Thr`, and `WordSetID` from other internal headers.

## Integration Points
Included by Helgrind modules that report errors and by startup code registering tool callbacks with Valgrind core.

## Risks
The header exposes many cross-module contracts but not the concrete `XError` layout, so callers must pass complete, valid Helgrind objects. Type-name overlap between `Thread` and libhb `Thr` requires care.

## Test/Build Signals
Build succeeds when all callbacks and recorders are implemented by `hg_errors.c`. Runtime signals are correctly categorized Helgrind diagnostics and suppression handling.
