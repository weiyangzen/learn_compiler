# Research: sources/valgrind/drd/drd_suppression.c

## Purpose
`drd_suppression.c` manages address-range suppression and address tracing for DRD. Suppressed ranges avoid race reports, while traced ranges let DRD focus diagnostics on selected addresses.

## Important APIs/Data Structures
Two bitmap globals back the module: `s_suppressed` and `s_traced`. `DRD_(g_any_address_traced)` is a fast global flag. Public APIs initialize state, start/finish suppressions, mark happens-before variables, query suppression/tracing, start/stop tracing ranges, and clean up range state when memory stops being used.

## Control Flow
`DRD_(suppression_init)` allocates both bitmaps. Suppression marks ranges as stores in `s_suppressed`; finish clears store marks. `mark_hbvar` records a load mark in the same bitmap so `range_contains_suppression_or_hbvar` can detect either kind. Tracing marks ranges as loads, and persistent tracing also marks stores so deallocation cleanup only removes non-persistent load marks. `suppression_stop_using_mem` clears suppressions and non-persistent tracing for a freed range.

## Dependencies
The module depends on `pub_drd_bitmap` operations, Valgrind assertions, stacktrace printing, thread-state helpers, and debug messaging.

## Integration Points
Allocation wrappers and thread stack cleanup call stop-using-memory paths that should reach this module. Race-report filtering and client requests query `is_suppressed`, `is_any_suppressed`, and tracing predicates.

## Risks
Suppression and hb-variable state share the same bitmap with access-type encoding, so callers must use the correct query for full suppression versus any marker. Persistent tracing survives deallocation by design, which can surprise tests that expect address reuse to reset all tracing state.

## Test/Build Signals
Tests should cover full versus partial suppression, hb-variable marking, persistent versus non-persistent tracing, and deallocation cleanup. Build requires bitmap APIs for store/load/access markers.
