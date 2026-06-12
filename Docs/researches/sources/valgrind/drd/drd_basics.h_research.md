# Research: sources/valgrind/drd/drd_basics.h

## Purpose
`drd_basics.h` provides minimal definitions used throughout DRD. It centralizes the symbol-prefix macro and the type used for DRD-assigned thread identifiers.

## Important APIs/Data Structures
The key macro is `DRD_(str)`, which expands names through `VGAPPEND(vgDrd_, str)`. This gives all DRD internal symbols a consistent Valgrind tool prefix. The key type is `typedef UInt DrdThreadId`.

## Control Flow
There is no runtime control flow. The file affects compilation by normalizing symbol names and by making `DrdThreadId` available to other headers and source files.

## Dependencies
It includes `pub_tool_basics.h` for `Addr` and Valgrind base integer types such as `UInt`. It is intentionally small because many other DRD files include it.

## Integration Points
Almost every listed DRD file either includes this header directly or indirectly. `drd_clientobj.h`, `drd_barrier.h`, `drd_clientreq.h`, `drd_hb.h`, and the intercept files rely on it for exported symbol naming or thread IDs.

## Risks
Changing `DRD_()` would rename internal symbols and break cross-file linkage. Changing `DrdThreadId` width would affect OSet keys in modules like barriers and hb annotations, where code asserts or assumes compatibility with `UWord`.

## Test/Build Signals
The build is the main signal: link failures would immediately show prefix mismatches, and compile-time type errors would expose `DrdThreadId` changes. Barrier and hb assertions also indirectly validate that `DrdThreadId` fits in their OSet key fields.
