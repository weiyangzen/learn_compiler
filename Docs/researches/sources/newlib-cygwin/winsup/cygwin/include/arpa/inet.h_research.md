# Research: sources/newlib-cygwin/winsup/cygwin/include/arpa/inet.h

## Purpose
Declares standard Internet address conversion functions for Cygwin.

## Important APIs/Data Structures
The header declares `inet_addr`, `inet_aton`, `inet_lnaof`, `inet_makeaddr`, `inet_netof`, `inet_network`, `inet_ntoa`, `inet_pton`, and `inet_ntop` when `__INSIDE_CYGWIN_NET__` is not defined. It relies on `struct in_addr`, `in_addr_t`, and `socklen_t`.

## Control Flow
No runtime control flow exists; this is a C/C++ declaration wrapper.

## Dependencies
It includes `<netinet/in.h>` for address and socket types and wraps prototypes in `extern "C"` for C++.

## Integration Points
Applications include `<arpa/inet.h>` for IPv4/IPv6 presentation and network-byte-order conversions. Cygwin networking internals can define `__INSIDE_CYGWIN_NET__` to avoid conflicting declarations.

## Risks
Prototype visibility depends on `__INSIDE_CYGWIN_NET__`. Any mismatch with implementation signatures breaks ABI or C++ linkage.

## Test/Build Signals
Compile tests should include the header from C and C++. Runtime tests should cover IPv4 legacy APIs and `inet_pton`/`inet_ntop` for IPv4 and IPv6.
