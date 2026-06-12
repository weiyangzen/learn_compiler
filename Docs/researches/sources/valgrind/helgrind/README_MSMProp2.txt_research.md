# Research: sources/valgrind/helgrind/README_MSMProp2.txt

## Purpose
Design note explaining MSMProp2, a simplified but functionally equivalent memory state machine derived from MSMProp1 for data-race detection.

## Important APIs/Data Structures
The conceptual states are `New`, `Read(VTS, LS)`, and `Write(VTS, LS)`, where `VTS` is a vector timestamp and `LS` is a lockset. Key operations are vector-clock `join`, happens-before comparison `hb`, and lockset intersection.

## Control Flow
The document starts from MSMProp1's segment-set condition, proves it can be represented by a single joined vector timestamp, and then presents state transition rules E1 through E6w for reads and writes. Each transition describes old state, operation, guard, new state, and race condition.

## Dependencies
Depends conceptually on vector clocks, happens-before ordering, locksets, and the previous MSMProp1 proposal. It points readers to `README_YARD.txt` for the different YARD state machine.

## Integration Points
Provides design context for Helgrind/libhb race-detection logic and historical choices in state representation.

## Risks
It is explanatory documentation, not executable specification. Implementations must still maintain the exact lockset and vector-clock semantics described by the transition table.

## Test/Build Signals
No direct build signal. Indirect validation comes from Helgrind race-detection tests that exercise read/write transitions, lockset protection, and happens-before ordering.
