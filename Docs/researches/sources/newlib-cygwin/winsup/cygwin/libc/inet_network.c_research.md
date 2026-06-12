# Research: sources/newlib-cygwin/winsup/cygwin/libc/inet_network.c

## Purpose

`inet_network.c` implements Cygwin's `cygwin_inet_network`, a historical parser for IPv4 network numbers rather than full socket addresses.

## Important APIs/Data Structures

The public API is `cygwin_inet_network(const char *cp)`. It uses an `in_addr_t parts[4]` array, base detection for decimal, octal, and hexadecimal values, and returns `INADDR_NONE` on invalid input.

## Control Flow

The function repeatedly parses numeric components separated by dots. Each intermediate dotted component must fit in one byte, and at the end up to four parts are packed left-to-right into an `in_addr_t` by shifting eight bits per component. Non-space trailing characters and missing digits cause failure.

## Dependencies

Dependencies are `winsup.h`, `<netinet/in.h>`, `<arpa/inet.h>`, `<ctype.h>`, and standard integer operations. Non-Cygwin weak alias code is present but excluded for Cygwin.

## Integration Points

This function supports legacy network-number APIs used by network utilities and imported libc consumers. It complements `inet_addr.c` but returns host-order packed network components instead of a `struct in_addr` value.

## Risks

Risks include obsolete semantics, `INADDR_NONE` ambiguity, and input forms that differ from modern `inet_pton`. The parser only validates intermediate parts against byte range, so compatibility expectations need explicit tests.

## Test/Build Signals

Build signals are successful Cygwin libc compilation. Tests should cover valid decimal/octal/hex network numbers, dotted one-to-four-part forms, invalid octal digits, too many components, overflowed dotted components, and trailing junk.
