# Research: sources/musl/include/netinet/icmp6.h

## Purpose
Defines ICMPv6 message headers, neighbor discovery structures, option records, filters, and message type/code constants. The file has 305 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `icmp6_filter`, `icmp6_hdr`, `nd_router_solicit`, `nd_router_advert`, `nd_neighbor_solicit`, `nd_neighbor_advert`, `nd_redirect`, `nd_opt_hdr`, `nd_opt_prefix_info`, `nd_opt_rd_hdr`, `nd_opt_mtu`, `mld_hdr`, `icmp6_router_renum`, `rr_pco_match`, `rr_pco_use`, `rr_result`, plus 2 more. Representative object-like macros/constants include `ICMP6_FILTER`, `ICMP6_FILTER_BLOCK`, `ICMP6_FILTER_PASS`, `ICMP6_FILTER_BLOCKOTHERS`, `ICMP6_FILTER_PASSONLY`, `icmp6_data32`, `icmp6_data16`, `icmp6_data8`, `icmp6_pptr`, `icmp6_mtu`, `icmp6_id`, `icmp6_seq`, `icmp6_maxdelay`, `ICMP6_DST_UNREACH`, `ICMP6_PACKET_TOO_BIG`, `ICMP6_TIME_EXCEEDED`, `ICMP6_PARAM_PROB`, `ICMP6_INFOMSG_MASK`, `ICMP6_ECHO_REQUEST`, `ICMP6_ECHO_REPLY`, plus 8 more. Function-like macros include `ICMP6_FILTER_WILLPASS`, `ICMP6_FILTER_WILLBLOCK`, `ICMP6_FILTER_SETPASS`, `ICMP6_FILTER_SETBLOCK`, `ICMP6_FILTER_SETPASSALL`, `ICMP6_FILTER_SETBLOCKALL`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `stdint.h`, `string.h`, `sys/types.h`, `netinet/in.h`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `stdint.h`, `string.h`, `sys/types.h`, `netinet/in.h` for prerequisite types, constants, or architecture-specific layout. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/netinet/icmp6.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. ABI smoke tests should compare structure sizes, offsets, and constants against kernel or protocol expectations.
