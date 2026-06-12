# Research: sources/valgrind/drd/drd_hb.h

## Purpose
`drd_hb.h` declares the internal interface for DRD's user-defined happens-before annotation model.

## Important APIs/Data Structures
It forward-declares `struct hb_info` and exposes trace configuration, lookup/allocation, happens-before, happens-after, and happens-done functions. All annotation operations take a `DrdThreadId` and/or client `Addr`.

## Control Flow
The header defines no runtime control flow. It separates public client request dispatch from the hb implementation.

## Dependencies
It includes `drd_thread.h` for `DrdThreadId` and Valgrind basics for `Addr` and `Bool`.

## Integration Points
`drd_clientreq.c` calls this interface for public annotation requests. `drd_main.c` configures tracing. `drd_hb.c` implements the functions using the client-object registry and vector-clock operations.

## Risks
Because the interface accepts arbitrary addresses, callers must ensure that the address is an hb annotation object rather than another synchronization object. Thread IDs must be DRD IDs, not Valgrind thread IDs.

## Test/Build Signals
Builds validate prototypes against the dispatcher and implementation. Runtime tracing and annotation behavior tests validate that the interface is wired correctly.
