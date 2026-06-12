# Research: sources/valgrind/drd/drd_vc.h

## Purpose
`drd_vc.h` defines DRD's vector-clock representation and public operations for happens-before ordering.

## Important APIs/Data Structures
`VCElem` stores a `DrdThreadId` and counter. `VectorClock` stores capacity, size, a pointer to active storage, and `preallocated[VC_PREALLOCATED]` for small clocks. The header declares lifecycle, copy, increment, ordering, min/combine, print, check, and test functions, plus inline `DRD_(vc_lte)`.

## Control Flow
Callers initialize a vector clock, increment the current thread when creating a new segment, combine clocks when synchronization imposes ordering, and compare clocks to decide whether two segments are ordered or concurrent.

## Dependencies
The header depends on `pub_tool_basics.h`, `drd_basics.h`, and Valgrind assertions.

## Integration Points
`Segment` embeds `VectorClock`; thread conflict-set computation and synchronization object modeling rely on `vc_lte` and `vc_combine`. Debug and trace output use the print helpers.

## Risks
The inline `vc_lte` assumes both clocks are sorted by thread ID and treats missing counters as not less-than-or-equal. Since it is inline and widely used, semantic changes would affect core race detection.

## Test/Build Signals
Compile-time signals include the availability of `DrdThreadId` and `UInt`. Runtime tests should exercise the inline comparison through race-ordering scenarios as well as direct vector-clock unit tests.
