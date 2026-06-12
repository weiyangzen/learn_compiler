# Research: sources/valgrind/include/pub_tool_replacemalloc.h

## Purpose

`pub_tool_replacemalloc.h` declares helper APIs and options for tools that replace client `malloc`, `free`, C++ allocation, and aligned allocation families.

## Important APIs and Data Structures

Client allocation helpers include `VG_(cli_malloc)`, `VG_(cli_realloc)`, `VG_(cli_free)`, and `VG_(cli_malloc_usable_size)`. Deferred-free statistics are exposed as `VG_(free_queue_volume)` and `VG_(free_queue_length)`. `VG_(addr_is_in_block)` checks an address against a block including redzones. Options include `VG_(clo_trace_malloc)`, `VG_(clo_alignment)`, `VG_(clo_realloc_zero_bytes_frees)`, `VG_(replacement_malloc_process_cmd_line_option)`, and `VG_(malloc_effective_client_redzone_size)`. `AlignedAllocKind` and `struct AlignedAllocInfo` describe the origin and parameters of aligned allocation/deallocation cases.

## Control Flow

A malloc-replacing tool registers replacement callbacks through `VG_(needs_malloc_replacement)`, typically links replacement preload support, and uses the `cli_*` helpers for actual allocation. Command-line processing can delegate malloc-related options to `VG_(replacement_malloc_process_cmd_line_option)`. Tools can query effective redzone size after malloc replacement has been requested.

## Dependencies

It includes `pub_tool_basics.h` for `Addr`, `SizeT`, and primitive types. It depends on the replacement malloc implementation and on redirection/preload support from the broader Valgrind system.

## Integration Points

This header integrates with `pub_tool_tooliface.h` malloc replacement registration, `pub_tool_redir.h` symbol replacement, Memcheck/Massif-style heap tracking, mallinfo-like statistics, and client allocation wrappers.

## Risks

Calling `VG_(malloc_effective_client_redzone_size)` before `VG_(needs_malloc_replacement)` is an error. Deferred-free statistics must be maintained accurately by tools that queue freed blocks. Aligned allocation variants have subtly different error conditions, so `AlignedAllocInfo` must be filled correctly for diagnostics.

## Test and Build Signals

Signals include malloc/free/realloc smoke tests, redzone boundary checks, aligned allocation error tests, `realloc(ptr, 0)` option behavior, deferred free queue accounting, and replacement preload linkage tests.
