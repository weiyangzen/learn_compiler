# Research: sources/uclibc-ng/libc/inet/ntohl.c

## Purpose
Implements host/network byte-order conversion functions for 16-bit and 32-bit integer values.

## Important APIs/Data Structures
Exports `ntohl`, `htonl as a strong alias`, `ntohs`, `and htons as a strong alias. Uses __BYTE_ORDER`, `__BIG_ENDIAN`, `__LITTLE_ENDIAN`, `__bswap_32`, `and __bswap_16`.

## Control Flow
Each conversion returns the input unchanged on big-endian targets and byte-swaps on little-endian targets. Unsupported byte-order configurations fail at compile time.

## Dependencies
Depends on `<netinet/in.h>` for types and byte-order macros plus libc hidden-definition/alias macros.

## Integration Points
Selected by the inet makefile for IP builds and crypt implementation needs. Used throughout inet parsing, service port conversion, and application ABI.

## Risks
Byte-order macros must be set correctly by the architecture headers. Strong aliases mean changes to one function affect the corresponding inverse conversion symbol.

## Test/Build Signals
Compile on big- and little-endian targets. Tests should verify 16-bit and 32-bit known patterns and symbol availability for all four APIs.
