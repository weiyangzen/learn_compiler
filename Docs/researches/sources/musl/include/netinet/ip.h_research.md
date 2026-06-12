# Research: sources/musl/include/netinet/ip.h

## Purpose
Defines IPv4 header, timestamp, option, fragmentation, and firewall mark structures/constants. The file has 199 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `timestamp`, `iphdr`, `ip`, `ip_timestamp`. Representative object-like macros/constants include `IP_RF`, `IP_DF`, `IP_MF`, `IP_OFFMASK`, `IPVERSION`, `IP_MAXPACKET`, `IPTOS_ECN_MASK`, `IPTOS_ECN_NOT_ECT`, `IPTOS_ECN_ECT1`, `IPTOS_ECN_ECT0`, `IPTOS_ECN_CE`, `IPTOS_DSCP_MASK`, `IPTOS_DSCP_AF11`, `IPTOS_DSCP_AF12`, `IPTOS_DSCP_AF13`, `IPTOS_DSCP_AF21`, `IPTOS_DSCP_AF22`, `IPTOS_DSCP_AF23`, `IPTOS_DSCP_AF31`, `IPTOS_DSCP_AF32`, plus 8 more. Function-like macros include `IPTOS_ECN`, `IPTOS_DSCP`, `IPTOS_CLASS`, `IPTOS_TOS`, `IPTOS_PREC`, `IPOPT_COPIED`, `IPOPT_CLASS`, `IPOPT_NUMBER`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `stdint.h`, `netinet/in.h`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `stdint.h`, `netinet/in.h` for prerequisite types, constants, or architecture-specific layout. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/netinet/ip.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. ABI smoke tests should compare structure sizes, offsets, and constants against kernel or protocol expectations.
