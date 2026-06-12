# Research: sources/uclibc-ng/include/ifaddrs.h

## Purpose
`ifaddrs.h` declares the BSD/GNU network interface address enumeration API. It provides a linked-list representation of interface addresses and functions to allocate and free that list.

## Important APIs/data structures
`struct ifaddrs contains ifa_next`, `ifa_name`, `ifa_flags`, `ifa_addr`, `ifa_netmask`, `a union for ifa_broadaddr or ifa_dstaddr`, `and ifa_data. APIs are getifaddrs(struct ifaddrs **ifap) and freeifaddrs(struct ifaddrs *ifa)`.

## Control flow
Callers pass an output pointer to `getifaddrs`, receive a dynamically allocated linked list on success, iterate through nodes, inspect addresses and flags, then pass the original list to `freeifaddrs`.

## Dependencies
The header includes `<features.h>` and `<sys/socket.h>` for `struct sockaddr`. It defines `ifa_broadaddr` and `ifa_dstaddr` macros unless another networking header has already done so.

## Integration points
Networking tools, service discovery, interface configuration, and tests use this header. The implementation integrates with kernel interface enumeration mechanisms and address-family-specific data.

## Risks
List ownership is explicit: freeing individual nodes or using normal `free is incorrect. ifa_addr`, `ifa_netmask`, `and union fields may be null depending on interface/address family. Macro aliases must not conflict with <net/if.h>` definitions.

## Test/build signals
Compile tests should include this header alone and with `<net/if.h>`. Runtime tests should call `getifaddrs`, verify at least loopback-style entries on normal systems, inspect null-safe fields, and run under leak checking to confirm `freeifaddrs` releases all storage.
