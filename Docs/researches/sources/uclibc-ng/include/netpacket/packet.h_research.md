# Research: sources/uclibc-ng/include/netpacket/packet.h

## Purpose

`packet.h` defines Linux AF_PACKET socket address and membership structures used by packet capture, link-layer injection, and promiscuous/multicast membership management.

## Important APIs and Data Structures

The key structures are `struct sockaddr_ll and struct packet_mreq. Constants identify packet direction/type (PACKET_HOST`, `PACKET_BROADCAST`, `PACKET_OUTGOING`, `etc.)`, `socket options (PACKET_ADD_MEMBERSHIP`, `PACKET_RX_RING`, `PACKET_STATISTICS`), and membership modes.

## Control Flow

No executable control flow is present. Callers fill `sockaddr_ll` for bind/send operations or `packet_mreq` for `setsockopt`, while the kernel interprets the constants.

## Dependencies

The file is intentionally self-contained and uses primitive C integer types. It relies on Linux AF_PACKET semantics and socket APIs from other headers.

## Integration Points

It integrates with libpcap-like tools, custom packet sniffers, ARP/LLDP utilities, and low-level networking tests that need link-layer metadata without including kernel headers directly.

## Risks

The main risks are kernel-version feature gaps and ABI mismatch with `<linux/if_packet.h>`. The eight-byte hardware address arrays are fixed and may not hold every link-layer address form.

## Test and Build Signals

Build signals are include-only compilation, `sizeof(struct sockaddr_ll)` checks against expected Linux ABI, and packet socket smoke tests when the host permits AF_PACKET.
