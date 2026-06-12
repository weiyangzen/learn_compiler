# Research: sources/uclibc-ng/include/net/route.h

## Purpose
Defines routing table ioctl structures and route flag constants for IPv4 and optional IPv6 routing.

## Important APIs/Data Structures
Exports `struct rtentry`, compatibility alias `rt_mss`, optional `struct in6_rtmsg`, route flags `RTF_*`, cache/control flags `RTCF_*`, route class macros, and optional netlink route message constants `RTMSG_*`.

## Control Flow
Word-size branches adjust padding in `struct rtentry`. IPv6-related structures and message constants are visible when `__UCLIBC_HAS_IPV6__` is set or strict headers are disabled.

## Dependencies
Includes `<features.h>`, `<sys/socket.h>`, `<sys/types.h>`, `<netinet/in.h>`, `and bits/wordsize.h`.

## Integration Points
Used by route-manipulation tools and socket ioctls such as `SIOCADDRT` and `SIOCDELRT`.

## Risks
Padding and field order are kernel ABI details. IPv6 exposure under non-strict headers can make declarations visible even if runtime IPv6 support is disabled.

## Test/Build Signals
Compile tests should instantiate `struct rtentry` on 32-bit and 64-bit targets and check IPv6 route declarations under both feature configurations.
