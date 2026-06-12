# Research: sources/uclibc-ng/include/net/if_packet.h

## Purpose
Defines the legacy Linux `SOCK_PACKET` address structure.

## Important APIs/Data Structures
Exports `struct sockaddr_pkt` with `__SOCKADDR_COMMON(spkt_)`, a 14-byte device name field, and packet protocol field.

## Control Flow
No runtime flow; the header only declares the compatibility structure.

## Dependencies
Includes `<features.h>` and `bits/sockaddr.h` for sockaddr common layout macros.

## Integration Points
Supports old Linux 2.0-era packet socket users. Newer AF_PACKET code generally uses kernel packet headers rather than this legacy address shape.

## Risks
The 14-byte device field is smaller than `IF_NAMESIZE`, so modern interface names can be truncated. The interface is explicitly legacy compared with AF_PACKET.

## Test/Build Signals
Compile-only tests should include the header and verify `struct sockaddr_pkt` fields are accessible.
