# Research: sources/uclibc-ng/libc/inet/netlinkaccess.h

## Purpose
Declares internal netlink helper types and functions shared by libc inet code that enumerates network interfaces and addresses.

## Important APIs/Data Structures
Important structures are the netlink handle/result list types used by `if_index.c` and `ifaddrs.c`. Important helper declarations include open, request, free, and close operations for netlink state.

## Control Flow
As a header, it has no standalone runtime flow. Including files allocate a handle, open a netlink socket, request kernel data, walk stored response buffers, free the response list, and close the handle.

## Dependencies
Depends on Linux netlink headers, socket types, and kernel routing message definitions made visible by includers.

## Integration Points
Included by listed interface enumeration sources. It is the internal contract between high-level libc APIs and low-level netlink access routines.

## Risks
Structure layout and ownership rules must remain synchronized with all includers. Because response buffers are shared through linked results, double-free or stale-pointer mistakes are possible if callers misunderstand ownership.

## Test/Build Signals
Compile `if_index.c` and `ifaddrs.c` together under netlink-enabled configurations. Runtime interface enumeration exercises the declared contract.
