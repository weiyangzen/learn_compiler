# Research: sources/uclibc-ng/include/neteconet/ec.h

## Purpose
Defines Linux AF_ECONET socket address structures and Econet event/status constants.

## Important APIs/Data Structures
Exports `struct ec_addr`, `struct sockaddr_ec`, `event types ECTYPE_PACKET_RECEIVED and ECTYPE_TRANSMIT_STATUS`, `plus transmit result codes such as ECTYPE_TRANSMIT_OK and ECTYPE_TRANSMIT_LINE_JAMMED`.

## Control Flow
Pure declarative header; no functions or feature gates beyond the include guard.

## Dependencies
Includes `<features.h>` and `bits/sockaddr.h` for sockaddr common fields.

## Integration Points
Used by applications working with Linux Econet sockets and address structures.

## Risks
Econet support is platform/kernel dependent. The cookie and small address fields are ABI layout details and should not be resized.

## Test/Build Signals
Compile-only tests should instantiate `struct sockaddr_ec`; runtime validation requires AF_ECONET kernel support.
