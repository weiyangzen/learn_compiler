# Research: sources/uclibc-ng/include/netinet/in.h

## Purpose
Defines core Internet address families, protocol numbers, IPv4/IPv6 address and socket structures, multicast request structures, byte-order conversion APIs, and optional IPv6 helpers.

## Important APIs/Data Structures
Exports `IPPROTO_*`, `in_port_t`, `in_addr_t`, `struct in_addr`, `address class macros`, `struct in6_addr`, `struct sockaddr_in`, `optional struct sockaddr_in6`, `multicast structures (ip_mreq`, `ipv6_mreq`, `group_req`, `filters)`, `ntohl/ntohs/htonl/htons`, `IPv6 address classification macros`, `bindresvport()`, and GNU packet info structs.

## Control Flow
Feature and configuration gates control IPv6 visibility, multicast/filter structs, GNU extensions, and optimized byte-order macros. Under optimization, endian checks replace conversion calls with identity or byteswap macros.

## Dependencies
Includes `<features.h>`, `<stdint.h>`, `<sys/socket.h>`, `<bits/types.h>`, `bits/in.h`, `<endian.h>`, `and bits/byteswap.h`.

## Integration Points
This is a foundational networking header used by resolver APIs, TCP/IP protocol headers, routing, multicast, and socket applications.

## Risks
Address and sockaddr layouts are ABI-critical. IPv6 symbols may be visible when strict headers are disabled even if IPv6 runtime support is absent. Byte-order macros can evaluate arguments differently than function calls in optimized builds.

## Test/Build Signals
Compile on big- and little-endian targets if possible; verify `sizeof(struct sockaddr_in)`, IPv6 gates, byte-order conversions, and multicast struct sizing macros.
