# Research: sources/musl/include/netinet/in.h

## Purpose
Defines IPv4/IPv6 socket address structures, protocol numbers, address classification macros, multicast options, and byte-order APIs. The file has 418 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Typedefs include `in_port_t`, `in_addr_t`. Public records/enums include `in_addr`, `sockaddr_in`, `in6_addr`, `sockaddr_in6`, `ipv6_mreq`, `ip_opts`, `ip_mreq`, `ip_mreqn`, `ip_mreq_source`, `ip_msfilter`, `group_req`, `group_source_req`, `group_filter`, `in_pktinfo`, `in6_pktinfo`, `ip6_mtuinfo`. Function declarations include `htonl`, `htons`, `ntohl`, `ntohs`. Extern objects include `in6addr_loopback`. Representative object-like macros/constants include `s6_addr`, `s6_addr16`, `s6_addr32`, `IN6ADDR_ANY_INIT`, `IN6ADDR_LOOPBACK_INIT`, `INET_ADDRSTRLEN`, `INET6_ADDRSTRLEN`, `IPPORT_RESERVED`, `IPPROTO_IP`, `IPPROTO_HOPOPTS`, `IPPROTO_ICMP`, `IPPROTO_IGMP`, `IPPROTO_IPIP`, `IPPROTO_TCP`, `IPPROTO_EGP`, `IPPROTO_PUP`, `IPPROTO_UDP`, `IPPROTO_IDP`, `IPPROTO_TP`, `IPPROTO_DCCP`, plus 8 more. Function-like macros include `INADDR_ANY`, `INADDR_BROADCAST`, `INADDR_NONE`, `INADDR_LOOPBACK`, `INADDR_DUMMY`, `INADDR_UNSPEC_GROUP`, `INADDR_ALLHOSTS_GROUP`, `INADDR_ALLRTRS_GROUP`, `INADDR_ALLSNOOPERS_GROUP`, `INADDR_MAX_LOCAL_GROUP`, `IN6_IS_ADDR_UNSPECIFIED`, `IN6_IS_ADDR_LOOPBACK`, `IN6_IS_ADDR_MULTICAST`, `IN6_IS_ADDR_LINKLOCAL`, `IN6_IS_ADDR_SITELOCAL`, `IN6_IS_ADDR_V4MAPPED`, plus 19 more.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `inttypes.h`, `sys/socket.h`. Conditional surfaces depend on `_GNU_SOURCE`, `_BSD_SOURCE`, `__cplusplus`.

## Integration Points
Depends on `features.h`, `inttypes.h`, `sys/socket.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/netinet/in.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations. ABI smoke tests should compare structure sizes, offsets, and constants against kernel or protocol expectations.
