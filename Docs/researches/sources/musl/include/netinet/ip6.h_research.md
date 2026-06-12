# Research: sources/musl/include/netinet/ip6.h

## Purpose
Defines IPv6 base and extension header structures plus option and fragment constants. The file has 141 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `ip6_hdr`, `ip6_hdrctl`, `ip6_ext`, `ip6_hbh`, `ip6_dest`, `ip6_rthdr`, `ip6_rthdr0`, `ip6_frag`, `ip6_opt`, `ip6_opt_jumbo`, `ip6_opt_nsap`, `ip6_opt_tunnel`, `ip6_opt_router`. Representative object-like macros/constants include `ip6_vfc`, `ip6_flow`, `ip6_plen`, `ip6_nxt`, `ip6_hlim`, `ip6_hops`, `IP6F_OFF_MASK`, `IP6F_RESERVED_MASK`, `IP6F_MORE_FRAG`, `IP6OPT_TYPE_SKIP`, `IP6OPT_TYPE_DISCARD`, `IP6OPT_TYPE_FORCEICMP`, `IP6OPT_TYPE_ICMP`, `IP6OPT_TYPE_MUTABLE`, `IP6OPT_PAD1`, `IP6OPT_PADN`, `IP6OPT_JUMBO`, `IP6OPT_NSAP_ADDR`, `IP6OPT_TUNNEL_LIMIT`, `IP6OPT_ROUTER_ALERT`, plus 4 more. Function-like macros include `IP6OPT_TYPE`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `stdint.h`, `netinet/in.h`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `stdint.h`, `netinet/in.h` for prerequisite types, constants, or architecture-specific layout. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/netinet/ip6.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. ABI smoke tests should compare structure sizes, offsets, and constants against kernel or protocol expectations.
