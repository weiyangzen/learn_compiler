# Research: sources/uclibc-ng/include/net/ethernet.h

## Purpose
Defines BSD-compatible Ethernet address/header structures and protocol constants.

## Important APIs/Data Structures
Exports packed `struct ether_addr`, `packed struct ether_header`, `EtherType constants such as ETHERTYPE_IP`, `ETHERTYPE_ARP`, `ETHERTYPE_IPV6`, `length constants (ETHER_ADDR_LEN`, `ETHER_HDR_LEN`, `ETHER_MIN_LEN`, `ETHER_MAX_LEN)`, `and ETHER_IS_VALID_LEN()`.

## Control Flow
This is declarative. It imports Linux Ethernet constants from `<linux/if_ether.h>` and maps BSD names to those values.

## Dependencies
Includes `<sys/cdefs.h>`, `<sys/types.h>`, `and <linux/if_ether.h>`.

## Integration Points
Used by packet parsers, ARP headers, and `netinet/ether.h` conversion functions.

## Risks
Packed layout is ABI-critical for raw frame parsing. Length macros include CRC semantics, while Linux frame sizes may omit CRC in some contexts, so callers must know which convention they need.

## Test/Build Signals
Compile tests should assert `sizeof(struct ether_addr) == ETH_ALEN` and `sizeof(struct ether_header) == ETH_HLEN`.
