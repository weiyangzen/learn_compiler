# Research: sources/uclibc-ng/include/netinet/ether.h

## Purpose
Declares Ethernet address text conversion and `/etc/ethers` hostname mapping APIs.

## Important APIs/Data Structures
Uses `struct ether_addr from <netinet/if_ether.h>. Declares ether_ntoa()`, `ether_ntoa_r()`, `ether_aton()`, `ether_aton_r()`, `ether_ntohost()`, `ether_hostton()`, `and ether_line()` when socket/IP support is configured.

## Control Flow
All conversion declarations are gated by `__UCLIBC_HAS_SOCKET__` or IPv4/IPv6 support. `_LIBC` defines `ETHER_FILE_NAME` for internal use.

## Dependencies
Includes `<features.h>` and `<netinet/if_ether.h>`.

## Integration Points
Used by network tools translating MAC addresses and resolving names from ethers database files.

## Risks
Non-reentrant `ether_ntoa()` and `ether_aton()` likely use static storage. Header visibility depends on uClibc network feature configuration.

## Test/Build Signals
Compile with socket enabled and disabled. Runtime tests should round-trip a MAC string through `ether_aton_r()` and `ether_ntoa_r()`.
