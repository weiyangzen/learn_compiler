# Research: sources/uclibc-ng/libc/inet/ether_addr.c

## Purpose
Implements Ethernet address string parsing and formatting helpers used by the libc ethers interface.

## Important APIs/Data Structures
Exports `ether_aton_r`, `ether_aton`, `ether_ntoa_r`, `and ether_ntoa. Uses struct ether_addr`, `ether_addr_octet[6]`, `static storage for non-reentrant APIs`, `and sprintf` for output formatting.

## Control Flow
`ether_aton_r` walks six colon-separated hexadecimal groups, accepting one or two hex digits per octet, stores each byte, and returns NULL on malformed input. `ether_aton` uses static storage. `ether_ntoa_r` formats six octets as lowercase hex groups, while `ether_ntoa` uses a static output buffer.

## Dependencies
Depends on `<netinet/ether.h>`, `<netinet/if_ether.h>`, character classification, stdio formatting, and libc hidden-definition macros.

## Integration Points
Used by `ethers.c` to parse `/etc/ethers` lines and built when socket or IP support enables ether helpers in `libc/inet/Makefile.in`.

## Risks
Non-reentrant functions use static storage. Comments note permissive trailing-data behavior after the last group, which may differ from stricter parsers. Formatting does not zero-pad octets.

## Test/Build Signals
Tests should parse one- and two-digit groups, reject bad separators/non-hex input, verify non-padded output formatting, and confirm `ethers.c` interoperability.
