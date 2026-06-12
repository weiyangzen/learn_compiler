# Research: sources/uclibc-ng/include/netinet/ip6.h

## Purpose
Defines IPv6 base header, extension headers, fragmentation fields, and option structures/constants.

## Important APIs/Data Structures
Exports `struct ip6_hdr`, `aliases for control fields`, `struct ip6_ext`, `ip6_hbh`, `ip6_dest`, `ip6_rthdr`, `ip6_rthdr0`, `ip6_frag`, `fragmentation masks`, `struct ip6_opt`, option type macros, padding/jumbo/NSAP/tunnel/router-alert option structs, and router alert values.

## Control Flow
Byte-order branches define fragment offset/more-fragment masks and router alert numeric values.

## Dependencies
Includes `<inttypes.h>` and `<netinet/in.h>`.

## Integration Points
Used by raw IPv6 sockets, ICMPv6, routing extension parsing, and network diagnostics.

## Risks
Some structures contain flexible-style trailing data represented by comments or zero-length arrays. Consumers must bounds-check packet buffers manually.

## Test/Build Signals
Compile tests should instantiate each header struct and verify byte-order masks on target endian configurations.
