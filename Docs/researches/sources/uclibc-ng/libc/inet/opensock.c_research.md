# Research: sources/uclibc-ng/libc/inet/opensock.c

## Purpose
Provides internal helper `__opensock`, which opens a datagram socket suitable for interface ioctl operations.

## Important APIs/Data Structures
Exports hidden `__opensock. Uses socket`, `AF_INET6`, `AF_INET`, `SOCK_DGRAM`, `and feature macros __UCLIBC_HAS_IPV6__ and __UCLIBC_HAS_IPV4__`.

## Control Flow
The function initializes `fd` to -1, tries an IPv6 datagram socket when IPv6 is enabled, falls back to IPv4 when IPv4 is enabled and the first attempt failed, then returns the descriptor or -1.

## Dependencies
Depends on socket support and kernel feature headers. Actual socket syscall implementation is supplied elsewhere in the inet build.

## Integration Points
Used by `if_index.c` to perform interface ioctls. Selected by the inet makefile when socket support is enabled.

## Risks
If both IPv4 and IPv6 are disabled, the helper always returns -1. Interface code must preserve errno behavior from failed socket creation where relevant.

## Test/Build Signals
Build socket-enabled configurations with IPv4-only and IPv6-enabled combinations. Runtime tests should confirm a valid descriptor is returned on normal systems and closed by callers.
