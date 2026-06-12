# Research: sources/uclibc-ng/libc/inet/ntop.c

## Purpose
Implements `inet_ntop` and `inet_pton` for IPv4 and, when enabled, IPv6 address presentation/binary conversion.

## Important APIs/Data Structures
Public APIs are `inet_ntop and inet_pton. Internal helpers include inet_ntop4`, `inet_ntop6`, `inet_pton4`, `and inet_pton6. It uses AF_INET`, `AF_INET6`, `socklen_t`, `u_char`, `IPv6 word arrays`, `and errno values ENOSPC/EAFNOSUPPORT`.

## Control Flow
`inet_ntop` dispatches by address family, formats IPv4 dotted decimal or IPv6 compressed text, checks destination size, and returns `dst` or NULL. `inet_pton` dispatches by family, validates strict IPv4 dotted quads or IPv6 text including `::` and embedded IPv4, writes only on success, and returns 1/0/-1 according to API contract.

## Dependencies
Depends on socket/inet/nameser headers, string/stdio helpers, character classification, errno, and the `__UCLIBC_HAS_IPV6__` feature macro.

## Integration Points
Selected by `libc/inet/Makefile.in` for IP-enabled builds. Used by applications and by resolver/address code that needs numeric conversion.

## Risks
IPv6 zero-run selection and embedded IPv4 handling are edge-case-heavy. Buffer-size checks use string lengths after formatting, so off-by-one regressions affect `ENOSPC` behavior. IPv6 code is compiled out entirely when the feature macro is disabled.

## Test/Build Signals
Tests should cover IPv4 valid/invalid strings, IPv6 compression, embedded IPv4, too-small output buffers, unsupported families, and IPv6-disabled builds.
