# Research: sources/newlib-cygwin/winsup/cygwin/include/search.h

## Purpose
Declares hash-table, binary-tree, linear-search, and queue insertion/removal APIs from POSIX/BSD search facilities.

## Important APIs/Data Structures
Important declarations include functions `hcreate`, `hdestroy`, `hsearch`, `hcreate_r`, `hdestroy_r`, `hsearch_r`, `insque`, `remque`; structs `entry`, `node`, `hsearch_data`, `internal_head`, `qelem`; typedefs `ENTRY`, `ACTION`, `VISIT`, `node_t`, `posix_tnode`; and macros/constants none declared. The header role is public C/POSIX compatibility include, C/C++ linkage guarded declarations, function prototype provider, ABI data-layout provider.

## Control Flow
At compile time, the include path enters through the `_SEARCH_H_` guard; then imports `sys/cdefs.h`, `sys/types.h` before exposing local declarations; conditional blocks gate declarations on `_SEARCH_H_`, `_SEARCH_PRIVATE`; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `sys/cdefs.h`, `sys/types.h`.

## Integration Points
Integrates as a libc-facing declaration header: applications include it to compile against functions implemented elsewhere in the Cygwin/Newlib runtime.

## Risks
structure and typedef changes can break ABI or binary compatibility; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures.
