# Research: sources/newlib-cygwin/include/som/clock.h

## Purpose
Defines the external SOM timestamp record used in SOM headers and compilation-unit records.

## Important APIs/Data Structures
`struct som_external_clock` stores `secs` and `nanosecs` as four-byte external fields.

## Control Flow
No runtime logic exists. Consumers decode two external integer fields into host time representations.

## Dependencies
Standalone header guarded by `_SOM_CLOCK_H`.

## Integration Points
Included by `som/aout.h` and any SOM backend code that needs to parse file, compile, or source timestamps.

## Risks
The fields are byte arrays, not host integers; direct arithmetic is invalid. Timestamp interpretation must match SOM endian and epoch conventions.

## Test/Build Signals
Fixture tests should decode known SOM timestamps and verify structure size/field offsets.
