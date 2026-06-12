# Research: sources/uclibc-ng/libc/inet/ifaddrs.c

## Purpose
Implements `getifaddrs` and `freeifaddrs`, collecting interface address, netmask, broadcast/destination, and link metadata into a libc-managed linked list.

## Important APIs/Data Structures
Public APIs are `getifaddrs and freeifaddrs. Important internals visible by function names include netlink message processing`, `getifaddrs_internal`, `struct ifaddrs`, `netlink request/response structures from netlinkaccess.h`, interface flags, and socket address storage for IPv4/IPv6/link data.

## Control Flow
The implementation opens a netlink handle, requests link/address data, counts and allocates result storage, walks returned netlink messages, fills `struct ifaddrs` entries and pointed-to socket addresses, then returns the list. `freeifaddrs` releases the allocation created by `getifaddrs`.

## Dependencies
Depends on netlink support, socket address definitions, interface constants, allocation routines, errno handling, and feature macros controlling kernel netlink assumptions.

## Integration Points
Used by applications and by `getaddrinfo.c` address-configuration checks. Selected by `libc/inet/Makefile.in` for IPv4/IPv6 builds.

## Risks
Netlink parsing is sensitive to message lengths, attributes, and kernel version behavior. The returned linked list contains many internal pointers into allocated storage, so partial-allocation cleanup must stay consistent. Address-family-specific fields can be absent depending on kernel data.

## Test/Build Signals
Tests should verify loopback/interface enumeration, IPv4 and IPv6 addresses where available, netmask/broadcast fields, repeated allocate/free cycles, and behavior when netlink requests fail.
