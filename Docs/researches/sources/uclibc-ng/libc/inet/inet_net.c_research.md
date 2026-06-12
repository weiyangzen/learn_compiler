# Research: sources/uclibc-ng/libc/inet/inet_net.c

## Purpose
Implements legacy IPv4 network-number parsing/formatting helpers for classful network notation.

## Important APIs/Data Structures
The file provides inet network APIs such as `inet_network` and related network formatting/parsing helpers depending on the visible implementation. It uses `in_addr_t`, byte-order helpers, numeric conversion, and classful IPv4 assumptions.

## Control Flow
The parser walks dotted numeric components, accumulates network-number fields, validates component ranges, and returns an `in_addr_t`-style network value. Formatting paths convert network components back to presentation text.

## Dependencies
Depends on inet headers, character/numeric conversion helpers, and byte-order functions from this directory.

## Integration Points
Selected by `libc/inet/Makefile.in` for IP-enabled builds and complements `addr.c` classful helpers.

## Risks
Classful network notation is legacy and can differ from CIDR expectations. Numeric shorthand and component range behavior are compatibility-sensitive.

## Test/Build Signals
Tests should cover class A/B/C network values, invalid characters/ranges, shorthand forms accepted by the file, and round trips with related inet helpers.
