# Research: sources/musl/include/netinet/ip_icmp.h

## Purpose
Defines ICMPv4 wire headers, timestamp/address-mask variants, filter helpers, and type/code constants. The file has 193 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `icmphdr`, `icmp_ra_addr`, `icmp`, `ih_idseq`, `ih_pmtu`, `ih_rtradv`. Representative object-like macros/constants include `ICMP_ECHOREPLY`, `ICMP_DEST_UNREACH`, `ICMP_SOURCE_QUENCH`, `ICMP_REDIRECT`, `ICMP_ECHO`, `ICMP_TIME_EXCEEDED`, `ICMP_PARAMETERPROB`, `ICMP_TIMESTAMP`, `ICMP_TIMESTAMPREPLY`, `ICMP_INFO_REQUEST`, `ICMP_INFO_REPLY`, `ICMP_ADDRESS`, `ICMP_ADDRESSREPLY`, `NR_ICMP_TYPES`, `ICMP_NET_UNREACH`, `ICMP_HOST_UNREACH`, `ICMP_PROT_UNREACH`, `ICMP_PORT_UNREACH`, `ICMP_FRAG_NEEDED`, `ICMP_SR_FAILED`, plus 8 more. Function-like macros include `ICMP_TSLEN`, `ICMP_ADVLENMIN`, `ICMP_ADVLEN`, `ICMP_INFOTYPE`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `stdint.h`, `netinet/in.h`, `netinet/ip.h`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `stdint.h`, `netinet/in.h`, `netinet/ip.h` for prerequisite types, constants, or architecture-specific layout. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/netinet/ip_icmp.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. ABI smoke tests should compare structure sizes, offsets, and constants against kernel or protocol expectations.
