# Research: sources/uclibc-ng/include/netinet/icmp6.h

## Purpose
Defines ICMPv6, Multicast Listener Discovery, and IPv6 Neighbor Discovery packet structures and constants.

## Important APIs/Data Structures
Exports `struct icmp6_filter`, `struct icmp6_hdr`, `ICMPv6 type/code constants`, `filter macros`, `neighbor discovery structs (nd_router_solicit`, `nd_router_advert`, `nd_neighbor_solicit`, `nd_neighbor_advert`, `nd_redirect)`, `option structs`, `struct mld_hdr`, and router-renumbering structures.

## Control Flow
The header is declarative but uses byte-order branches for neighbor-advertisement flag constants.

## Dependencies
Includes `<inttypes.h>`, `<string.h>`, `<sys/types.h>`, `and <netinet/in.h>`.

## Integration Points
Used by raw IPv6 socket programs, router discovery tools, and kernel-compatible packet parsing code.

## Risks
Filter macros index `icmp6_filt[(type) >> 5]` without bounds checks, so callers must pass valid 0-255 ICMPv6 types. Packet structs represent wire layouts and require network byte-order handling.

## Test/Build Signals
Compile tests should instantiate each packet struct and exercise `ICMP6_FILTER_SETBLOCK/PASS`. Packet-level tests should verify byte-order flag constants.
