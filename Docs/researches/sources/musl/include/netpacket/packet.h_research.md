# Research: sources/musl/include/netpacket/packet.h

## Purpose
Defines Linux AF_PACKET socket address, multicast request, packet statistics, ring, and fanout structures/constants. The file has 62 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `sockaddr_ll`, `packet_mreq`. Representative object-like macros/constants include `PACKET_HOST`, `PACKET_BROADCAST`, `PACKET_MULTICAST`, `PACKET_OTHERHOST`, `PACKET_OUTGOING`, `PACKET_LOOPBACK`, `PACKET_FASTROUTE`, `PACKET_ADD_MEMBERSHIP`, `PACKET_DROP_MEMBERSHIP`, `PACKET_RECV_OUTPUT`, `PACKET_RX_RING`, `PACKET_STATISTICS`, `PACKET_COPY_THRESH`, `PACKET_AUXDATA`, `PACKET_ORIGDEV`, `PACKET_VERSION`, `PACKET_HDRLEN`, `PACKET_RESERVE`, `PACKET_TX_RING`, `PACKET_LOSS`, plus 8 more.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Conditional surfaces depend on `__cplusplus`.

## Integration Points
Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/netpacket/packet.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. ABI smoke tests should compare structure sizes, offsets, and constants against kernel or protocol expectations.
