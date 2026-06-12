# Research: sources/valgrind/drd/drd_malloc_wrappers.h

## Purpose
`drd_malloc_wrappers.h` declares DRD's heap-allocation replacement interface and the callbacks used to synchronize heap lifetime with race-detection memory state.

## Important APIs/Data Structures
The header defines two callback types: `StartUsingMem(Addr, SizeT, UInt)` for ranges that become valid for client use and `StopUsingMem(Addr, SizeT)` for ranges leaving use. It exposes `DRD_(register_malloc_wrappers)`, `DRD_(malloclike_block)`, `DRD_(freelike_block)`, `DRD_(heap_addrinfo)`, and `DRD_(print_malloc_stats)`.

## Control Flow
Callers first register the replacement malloc suite with start/stop callbacks. Later, replacement functions and custom allocator client requests call `malloclike_block` and `freelike_block` to update DRD's allocation table. Diagnostics use `heap_addrinfo` to map an arbitrary address back to its allocation base, size, and allocation context.

## Dependencies
The header depends on `drd_basics.h` for `DRD_()` naming, `pub_tool_basics.h` for basic Valgrind types, and `pub_tool_execontext.h` for `ExeContext`.

## Integration Points
This interface is consumed by DRD initialization code and by allocation-related client-request handling outside this subset. It is also coupled to suppression/conflict-set cleanup through the registered stop-using-memory callback.

## Risks
The contract assumes non-null callbacks and that callers pass valid allocation bases to `freelike_block`. Misuse can produce stale allocation records or assertions in the C implementation.

## Test/Build Signals
Compilation verifies that public signatures match the Valgrind replacement-malloc code. Runtime tests should exercise malloc/free/realloc, custom malloc-like requests, and diagnostics that require allocation context lookup.
