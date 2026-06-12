# Research: sources/newlib-cygwin/winsup/cygwin/libc/inet_addr.c

## Purpose

`inet_addr.c` parses IPv4 address strings for Cygwin, including historical dotted forms and C-style decimal, octal, and hexadecimal numeric components.

## Important APIs/Data Structures

Public Cygwin APIs are `cygwin_inet_aton(const char *cp, struct in_addr *addr)` and `cygwin_inet_addr(const char *cp)`. The parser uses a four-byte `parts` array, numeric base detection, `INADDR_NONE`, and network-byte-order storage through `htonl`.

## Control Flow

`cygwin_inet_aton` scans one numeric component at a time, selects base from `0` or `0x`, rejects invalid octal digits, accepts dotted forms with one to four parts, allows trailing whitespace, validates component width according to the historical `a`, `a.b`, `a.b.c`, and `a.b.c.d` forms, and writes the combined address. `cygwin_inet_addr` wraps it and returns `INADDR_NONE` on parse failure.

## Dependencies

Dependencies are `winsup.h`, `<netinet/in.h>`, `<arpa/inet.h>`, `<ctype.h>`, `htonl`, and standard character classification routines. Non-Cygwin weak aliases are present but inactive for the Cygwin build.

## Integration Points

This parser is used by resolver and networking code that needs Cygwin-prefixed IPv4 conversion, including the listed mini resolver files.

## Risks

Risks include legacy numeric forms that modern users may not expect, `INADDR_NONE` ambiguity for `255.255.255.255` in the `inet_addr` wrapper, and strict octal rejection for `8` and `9` after a leading zero.

## Test/Build Signals

Build signals are successful inclusion in Cygwin net libc objects. Tests should cover decimal, octal, hexadecimal, one-to-four-part forms, broadcast address handling through `inet_aton`, invalid trailing bytes, invalid octal, overflowed components, and whitespace suffixes.
