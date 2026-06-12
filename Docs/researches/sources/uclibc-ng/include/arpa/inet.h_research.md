# Research: sources/uclibc-ng/include/arpa/inet.h

## Purpose
This header declares Internet address conversion and network-number helper functions.

## Important APIs/Data Structures
It defines `socklen_t if needed and declares inet_addr`, `inet_lnaof`, `inet_makeaddr`, `inet_netof`, `inet_network`, `inet_ntoa`, `uClibc inet_ntoa_r`, `inet_pton`, `inet_ntop`, `inet_aton`, `inet_neta`, `inet_net_ntop`, `inet_net_pton`, `inet_nsap_addr`, `and inet_nsap_ntoa`.

## Control Flow
There is no implementation flow. Feature-test macros expose BSD/GNU/XOPEN-like extensions in addition to the standard conversion routines.

## Dependencies
It depends on `<features.h> and <netinet/in.h> for struct in_addr`, `in_addr_t`, and address-family types.

## Integration Points
Networking code includes this header for IPv4/IPv6 textual/binary conversion APIs and legacy network number helpers.

## Risks
`inet_ntoa` returns static storage and is not thread-safe; `inet_ntoa_r` is uClibc-specific. Legacy classful helpers can be inappropriate for modern networking.

## Test/Build Signals
Compile and runtime checks for `inet_pton(AF_INET, "127.0.0.1", ...)` and `inet_ntop` validate core integration.
