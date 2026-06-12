# Research: sources/uclibc-ng/include/net/if.h

## Purpose
Declares network-interface name/index APIs and, under miscellaneous extensions, classic socket ioctl structures and flags.

## Important APIs/Data Structures
Defines `IF_NAMESIZE`, `struct if_nameindex`, `optional interface flags IFF_*`, `struct ifaddr`, `struct ifmap`, `struct ifreq`, `struct ifconf`, `and aliases like ifr_addr`, `ifr_mtu`, `and ifc_req. APIs are if_nametoindex()`, `if_indextoname()`, `if_nameindex()`, `and if_freenameindex()`.

## Control Flow
The POSIX name/index surface is always declared; ioctl data structures and flags require `__USE_MISC`.

## Dependencies
Depends on `<features.h>` and conditionally `<sys/types.h>` and `<sys/socket.h>`.

## Integration Points
Used by network configuration tools, socket ioctl callers, IPv6 multicast APIs, and PPP/shaper headers.

## Risks
`struct ifreq` is a kernel ABI shape, including fixed `IFNAMSIZ`. Changing union members or aliases breaks ioctl compatibility.

## Test/Build Signals
Compile tests should cover POSIX-only and `__USE_MISC` modes. Runtime tests can round-trip `lo` through `if_nametoindex()` and `if_indextoname()`.
