# Research: sources/uclibc-ng/include/netinet/udp.h

## Purpose

`udp.h` exposes the user-visible UDP protocol header layout and Linux UDP socket option constants for applications that inspect packets or call `setsockopt`/`getsockopt` at the UDP level.

## Important APIs and Data Structures

The central data structure is `struct udphdr`, `a union that supports both BSD field names (uh_sport`, `uh_dport`, `uh_ulen`, `uh_sum) and Linux/glibc-style names (source`, `dest`, `len`, `check). Constants include UDP_CORK`, `UDP_ENCAP`, `IPv6 checksum toggles`, `encapsulation type values`, `and SOL_UDP`.

## Control Flow

There is no runtime control flow. Inclusion defines fixed-width fields from `<stdint.h>`, makes the packet layout available, and lets callers choose socket options or encapsulation constants at compile time.

## Dependencies

The header depends on `<sys/types.h>` and `<stdint.h>`. Runtime behavior is supplied by the kernel UDP stack and socket APIs declared elsewhere.

## Integration Points

It integrates with raw packet parsers, network diagnostic tools, NAT traversal/IPsec/L2TP/GTP users, and code that needs ABI-compatible UDP header field names.

## Risks

The main risk is ABI drift: field size, order, or aliases must match kernel and glibc expectations. Socket option constants are Linux-specific and may be unsupported on older kernels even when compilation succeeds.

## Test and Build Signals

Useful signals are compiling a small program that includes `<netinet/udp.h>`, checking `sizeof(struct udphdr) == 8`, and building socket-option users against uClibc-ng headers.
