# Research: sources/uclibc-ng/include/protocols/timed.h

## Purpose

`timed.h` defines the packet structure and message type constants for the legacy BSD time synchronization daemon protocol.

## Important APIs and Data Structures

The key structure is `struct tsp`, `containing type`, `version`, `sequence number`, `unioned time/hop-count payload`, `and host name. Macros expose tsp_time and tsp_hopcnt. Constants cover TSPVERSION`, `ANYADDR`, `all TSP_* message types`, `and optional tsptype names when TSPTYPES` is defined.

## Control Flow

Consumers receive or send `tsp` packets and switch on `tsp_type` for election, master conflict, date, trace, and loop-detection behavior.

## Dependencies

It depends on `<features.h>` and uses standard time/address types made available through the surrounding libc environment.

## Integration Points

Integration points are timed daemon ports, compatibility protocol decoders, and tests involving historical network time election messages.

## Risks

The risks are obsolete protocol behavior, fixed host-name sizing, and wire compatibility issues from structure padding and byte order.

## Test and Build Signals

Signals include compiling timed users and validating message sizes/types with protocol fixtures.
