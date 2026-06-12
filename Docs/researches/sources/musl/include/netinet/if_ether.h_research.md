# Research: sources/musl/include/netinet/if_ether.h

## Purpose
Defines Ethernet protocol constants, ARP wire records, and compatibility aliases for low-level network code. The file has 149 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `ethhdr`, `ether_arp`. Representative object-like macros/constants include `ETH_ALEN`, `ETH_TLEN`, `ETH_HLEN`, `ETH_ZLEN`, `ETH_DATA_LEN`, `ETH_FRAME_LEN`, `ETH_FCS_LEN`, `ETH_MIN_MTU`, `ETH_MAX_MTU`, `ETH_P_LOOP`, `ETH_P_PUP`, `ETH_P_PUPAT`, `ETH_P_TSN`, `ETH_P_ERSPAN2`, `ETH_P_IP`, `ETH_P_X25`, `ETH_P_ARP`, `ETH_P_BPQ`, `ETH_P_IEEEPUP`, `ETH_P_IEEEPUPAT`, plus 8 more. Function-like macros include `ETHER_MAP_IP_MULTICAST`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations.

## Dependencies
Direct includes: `stdint.h`, `sys/types.h`, `net/ethernet.h`, `net/if_arp.h`.

## Integration Points
Depends on `stdint.h`, `sys/types.h`, `net/ethernet.h`, `net/if_arp.h` for prerequisite types, constants, or architecture-specific layout. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/netinet/if_ether.h` under the default musl feature profile. ABI smoke tests should compare structure sizes, offsets, and constants against kernel or protocol expectations.
