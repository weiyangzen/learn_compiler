# Research: sources/musl/include/netinet/udp.h

## Purpose
Defines UDP wire header and UDP socket option constants. The file has 46 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `udphdr`. Representative object-like macros/constants include `uh_sport`, `uh_dport`, `uh_ulen`, `uh_sum`, `UDP_CORK`, `UDP_ENCAP`, `UDP_NO_CHECK6_TX`, `UDP_NO_CHECK6_RX`, `UDP_SEGMENT`, `UDP_GRO`, `UDP_ENCAP_ESPINUDP_NON_IKE`, `UDP_ENCAP_ESPINUDP`, `UDP_ENCAP_L2TPINUDP`, `UDP_ENCAP_GTP0`, `UDP_ENCAP_GTP1U`, `UDP_ENCAP_RXRPC`, `TCP_ENCAP_ESPINTCP`, `SOL_UDP`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `stdint.h`. Conditional surfaces depend on `_GNU_SOURCE`, `__cplusplus`.

## Integration Points
Depends on `features.h`, `stdint.h` for prerequisite types, constants, or architecture-specific layout. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/netinet/udp.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. ABI smoke tests should compare structure sizes, offsets, and constants against kernel or protocol expectations.
