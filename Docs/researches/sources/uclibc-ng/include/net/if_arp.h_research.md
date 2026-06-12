# Research: sources/uclibc-ng/include/net/if_arp.h

## Purpose
Defines ARP protocol constants, fixed ARP headers, hardware type identifiers, and ARP ioctl request structures.

## Important APIs/Data Structures
Exports `MAX_ADDR_LEN`, `ARP opcodes ARPOP_*`, `struct arphdr`, `many ARPHRD_* hardware identifiers`, `struct arpreq`, `struct arpreq_old`, `ARP flags ATF_*`, `ARPD commands`, `and struct arpd_request`.

## Control Flow
The header is declarative and wraps declarations in `__BEGIN_DECLS`; no feature gates are used beyond normal include guarding.

## Dependencies
Includes `<sys/cdefs.h>`, `<sys/types.h>`, `and <sys/socket.h>`.

## Integration Points
Used by ARP utilities, Ethernet ARP definitions in `netinet/if_ether.h`, and socket ioctl interactions with the kernel ARP table.

## Risks
`struct arphdr` is only the fixed prefix; callers must parse variable address fields using `ar_hln` and `ar_pln`. `MAX_ADDR_LEN` is noted as kernel-internal and may not cover all modern link-layer addresses.

## Test/Build Signals
Compile tests should instantiate `struct arpreq` and `struct arphdr`; ABI tests should compare ioctl struct sizes with target kernel expectations.
