# Research: sources/uclibc-ng/libc/inet/if_index.c

## Purpose
Implements network interface index/name conversion APIs: `if_nametoindex`, `if_nameindex`, `if_freenameindex`, `and if_indextoname`.

## Important APIs/Data Structures
Uses `struct ifreq`, `struct ifconf`, `struct if_nameindex`, `ioctl requests such as SIOCGIFINDEX/SIOCGIFCONF/SIOCGIFNAME`, `optional netlink structures from netlinkaccess.h`, `and helper __opensock`.

## Control Flow
`if_nametoindex` opens a datagram socket and issues `SIOCGIFINDEX`. `if_nameindex` either enumerates via ioctl fallback or, when netlink is assumed, sends an `RTM_GETLINK` request and builds an allocated sentinel-terminated array. `if_indextoname` uses `SIOCGIFNAME` when available or scans `if_nameindex`; `if_freenameindex` releases the allocated list.

## Dependencies
Depends on socket/ioctl support, non-cancelable close, netlink helper declarations, malloc/strdup/strndup, errno mapping, and kernel interface constants.

## Integration Points
Selected by the inet makefile for IP-enabled builds. Used by applications and by address-configuration logic in `getaddrinfo.c`.

## Risks
Kernel feature macros select substantially different enumeration paths. The ioctl fallback uses stack allocation growth and assumes fixed `struct ifreq` sizing. Netlink parsing must validate sequence/pid and message types to avoid stale data.

## Test/Build Signals
Tests should run on systems with at least loopback, cover name-to-index and index-to-name round trips, empty/missing interfaces, allocation failure paths where injectable, and both netlink/ioctl build configurations.
