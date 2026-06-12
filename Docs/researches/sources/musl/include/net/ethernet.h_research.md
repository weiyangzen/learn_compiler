# Research: sources/musl/include/net/ethernet.h

## Purpose
Defines Ethernet frame/address sizes, protocol constants, and the canonical Ethernet header shape. The file has 55 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `ether_addr`, `ether_header`. Representative object-like macros/constants include `ETHERTYPE_PUP`, `ETHERTYPE_SPRITE`, `ETHERTYPE_IP`, `ETHERTYPE_ARP`, `ETHERTYPE_REVARP`, `ETHERTYPE_AT`, `ETHERTYPE_AARP`, `ETHERTYPE_VLAN`, `ETHERTYPE_IPX`, `ETHERTYPE_IPV6`, `ETHERTYPE_LOOPBACK`, `ETHER_ADDR_LEN`, `ETHER_TYPE_LEN`, `ETHER_CRC_LEN`, `ETHER_HDR_LEN`, `ETHERTYPE_TRAIL`, `ETHERTYPE_NTRAILER`, `ETHERMTU`. Function-like macros include `ETHER_MIN_LEN`, `ETHER_MAX_LEN`, `ETHER_IS_VALID_LEN`, `ETHERMIN`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `stdint.h`, `sys/types.h`, `netinet/if_ether.h`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `stdint.h`, `sys/types.h`, `netinet/if_ether.h` for prerequisite types, constants, or architecture-specific layout. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/net/ethernet.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. ABI smoke tests should compare structure sizes, offsets, and constants against kernel or protocol expectations.
