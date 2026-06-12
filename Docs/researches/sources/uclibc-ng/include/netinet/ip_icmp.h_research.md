# Research: sources/uclibc-ng/include/netinet/ip_icmp.h

## Purpose
Defines ICMPv4 header structures, type/code constants, and BSD-compatible rich ICMP packet layout.

## Important APIs/Data Structures
Exports Linux-style `struct icmphdr`, `ICMP type constants`, `destination-unreachable/redirect/time-exceeded codes`, `and under __USE_BSD`, `struct icmp_ra_addr`, `struct icmp`, `field aliases`, `packet length macros`, `additional type/code aliases`, `and ICMP_INFOTYPE()`.

## Control Flow
Base ICMP definitions are unconditional. BSD mode imports `<netinet/in.h>` and `<netinet/ip.h>` and exposes the larger compatibility structure.

## Dependencies
Includes `<sys/cdefs.h>`, `<sys/types.h>`, and conditionally IPv4 address/header dependencies.

## Integration Points
Used by ping/traceroute-style tools, raw ICMP sockets, and protocol parsers.

## Risks
Union aliases expose different interpretations of the same bytes; callers must select fields based on ICMP type/code and validate packet length before access.

## Test/Build Signals
Compile tests should cover base and BSD modes. Packet parser tests should verify `ICMP_ADVLEN()` calculations for returned IP headers.
