# Research: sources/uclibc-ng/include/netinet/if_ether.h

## Purpose
Bridges Linux Ethernet constants with BSD-compatible ARP-over-Ethernet declarations.

## Important APIs/Data Structures
Always includes Linux `<linux/if_ether.h>. Under __USE_BSD`, `exports struct ether_arp`, `field aliases (arp_hrd`, `arp_sha`, `etc.)`, `and ETHER_MAP_IP_MULTICAST()`.

## Control Flow
BSD-specific ARP structure and multicast mapping macro are guarded by `__USE_BSD`; otherwise the header primarily forwards Linux Ethernet definitions.

## Dependencies
Includes `<features.h>`, `<sys/types.h>`, `<linux/if_ether.h>`, `and under BSD mode <net/ethernet.h> and <net/if_arp.h>`.

## Integration Points
Used by Ethernet/ARP packet parsers and by `netinet/ether.h` for `struct ether_addr`.

## Risks
`ETHER_MAP_IP_MULTICAST()` treats the IPv4 address as a byte array and assumes caller passes a correctly laid-out address pointer. `struct ether_arp` is a wire format.

## Test/Build Signals
Compile tests should cover normal and BSD modes; ABI checks can verify `sizeof(struct ether_arp)` in BSD mode.
