# Research: sources/valgrind/helgrind/hg_basics.c

## Purpose
Defines small Helgrind memory helpers and global command-line option defaults shared across the tool.

## Important APIs/Data Structures
Implements `HG_(zalloc)`, `HG_(free)`, and `HG_(strdup)`. Defines globals including `HG_(clo_track_lockorders)`, `HG_(clo_cmp_race_err_addrs)`, `HG_(clo_history_level)`, `HG_(clo_delta_stacktrace)`, `HG_(clo_conflict_cache_size)`, `HG_(clo_sanity_flags)`, `HG_(clo_free_is_write)`, `HG_(clo_vts_pruning)`, `HG_(clo_check_stack_refs)`, `HG_(clo_show_events)`, and `HG_(clo_track_destroy)`.

## Control Flow
`HG_(zalloc)` asserts a positive size, allocates from Valgrind's tool allocator, zeroes the memory, and returns it. `HG_(free)` asserts non-null and frees. Option globals are initialized at load time, with delta stacktrace enabled only for validated x86/amd64 Linux builds.

## Dependencies
Depends on Valgrind tool allocation, libc base functions, assertions, and compile-time architecture/OS macros.

## Integration Points
Memory helpers are used throughout Helgrind modules for tool-arena allocations and WordFM construction. The option globals are read by race checking, error comparison, stack-history collection, pruning, and event tracing code.

## Risks
`HG_(free)` asserts on null, unlike normal `free`, so callers must guard optional allocations. Incorrect default option values can alter performance, memory usage, or report volume globally.

## Test/Build Signals
Build signal is successful linkage of all option globals referenced by other Helgrind modules. Runtime signals include default full history level, stack reference checking enabled, and lock-order tracking enabled.
