# Research: sources/uclibc-ng/libc/inet/in6_addr.c

## Purpose
Defines standard IPv6 address constants for uClibc when IPv6 support is enabled.

## Important APIs/Data Structures
Defines `in6addr_any` as all zeros and `in6addr_loopback` as `::1` under `__UCLIBC_HAS_IPV6__`. Marks `in6addr_loopback` as hidden data for libc-internal references.

## Control Flow
There is no runtime control flow; this file contributes data objects at link time when IPv6 is configured.

## Dependencies
Depends on `<netinet/in.h>` for `struct in6_addr` and on the `__UCLIBC_HAS_IPV6__` feature macro.

## Integration Points
Selected by `libc/inet/Makefile.in` only for IPv6 builds. Provides standard data symbols consumed by IPv6-aware applications and libc internals.

## Risks
The constants must have exact byte layout and symbol visibility. If IPv6 is disabled, code expecting these symbols must not be linked.

## Test/Build Signals
IPv6-enabled builds should export the constants; IPv6-disabled builds should omit the object. Tests can compare bytes for all-zero and loopback values.
