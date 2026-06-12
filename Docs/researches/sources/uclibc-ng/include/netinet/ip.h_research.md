# Research: sources/uclibc-ng/include/netinet/ip.h

## Purpose
Defines IPv4 packet header structures, timestamp option structures, and protocol option/TOS/fragment constants.

## Important APIs/Data Structures
Exports Linux-style `struct iphdr`, `BSD struct ip`, `struct timestamp`, `struct ip_timestamp`, `IPVERSION`, `IP_MAXPACKET`, `ECN/DSCP/TOS/precedence macros`, `fragment flags`, `and IP option constants such as IPOPT_RR`, `IPOPT_TS`, `IPOPT_LSRR`, `and IPOPT_SSRR`.

## Control Flow
Byte-order branches arrange version/header-length and timestamp flag bitfields. BSD-compatible structs are guarded by `__USE_BSD`.

## Dependencies
Includes `<features.h>`, `<sys/types.h>`, `and <netinet/in.h>`.

## Integration Points
Used by raw IPv4 socket applications, ICMP headers, route logic, packet inspection, and network diagnostics.

## Risks
Bitfield layout depends on correct `__BYTE_ORDER`. Packet structures represent network wire headers and require explicit byte-order conversion for multi-byte fields.

## Test/Build Signals
Compile tests should cover little- and big-endian configurations, BSD mode, and constants used by ICMP and raw socket code.
