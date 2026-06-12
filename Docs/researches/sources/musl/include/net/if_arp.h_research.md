# Research: sources/musl/include/net/if_arp.h

## Purpose
Defines ARP hardware/protocol identifiers and ARP request structures used by ioctl and packet tooling. The file has 142 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `arphdr`, `arpreq`, `arpreq_old`, `arpd_request`. Representative object-like macros/constants include `MAX_ADDR_LEN`, `ARPOP_REQUEST`, `ARPOP_REPLY`, `ARPOP_RREQUEST`, `ARPOP_RREPLY`, `ARPOP_InREQUEST`, `ARPOP_InREPLY`, `ARPOP_NAK`, `ARPHRD_NETROM`, `ARPHRD_ETHER`, `ARPHRD_EETHER`, `ARPHRD_AX25`, `ARPHRD_PRONET`, `ARPHRD_CHAOS`, `ARPHRD_IEEE802`, `ARPHRD_ARCNET`, `ARPHRD_APPLETLK`, `ARPHRD_DLCI`, `ARPHRD_ATM`, `ARPHRD_METRICOM`, plus 8 more.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `inttypes.h`, `sys/types.h`, `sys/socket.h`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `inttypes.h`, `sys/types.h`, `sys/socket.h` for prerequisite types, constants, or architecture-specific layout. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/net/if_arp.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. ABI smoke tests should compare structure sizes, offsets, and constants against kernel or protocol expectations.
