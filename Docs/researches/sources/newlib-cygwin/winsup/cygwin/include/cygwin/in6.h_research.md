# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/in6.h

## Purpose
Defines IPv6 address structures, address classification macros, multicast routing structures, and `sockaddr_in6` layout used by Cygwin networking headers.

## Important APIs/Data Structures
Important declarations include functions none declared; structs `in6_addr`, `ipv6_mreq`, `ipv6_rt_hdr`, `in6_pktinfo`, `sockaddr_in6`; typedefs `in_port_t`; and macros/constants `INET6_ADDRSTRLEN`, `IN6_ARE_ADDR_EQUAL(a, b)`, `IN6_IS_ADDR_UNSPECIFIED(addr)`, `IN6_IS_ADDR_LOOPBACK(addr)`, `IN6_IS_ADDR_MULTICAST(addr)`, `IN6_IS_ADDR_LINKLOCAL(addr)`, `IN6_IS_ADDR_SITELOCAL(addr)`, `IN6_IS_ADDR_V4MAPPED(addr)`, `IN6_IS_ADDR_V4COMPAT(addr)`, `IN6_IS_ADDR_MC_NODELOCAL(addr)`, `IN6_IS_ADDR_MC_LINKLOCAL(addr)`, `IN6_IS_ADDR_MC_SITELOCAL(addr)`, `IN6_IS_ADDR_MC_ORGLOCAL(addr)`, `IN6_IS_ADDR_MC_GLOBAL(addr)`, `s6_addr`, `s6_addr16`, `s6_addr32`, `IN6ADDR_ANY_INIT`, and 1 more. The header role is Cygwin-private public ABI include, ABI data-layout provider.

## Control Flow
At compile time, the include path enters through the `_CYGWIN_IN6_H` guard; conditional blocks gate declarations on `_CYGWIN_IN6_H`, `defined (__INSIDE_CYGWIN__) && !defined (_CYGWIN_IN_H)`; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
Cygwin runtime headers and Newlib type definitions; socket address, protocol, and byte-order definitions.

## Integration Points
Integrates with the Cygwin socket layer, libc networking APIs, and source compatibility for BSD/Linux networking consumers that include the standard header names.

## Risks
structure and typedef changes can break ABI or binary compatibility; macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds; protocol constants must match BSD/Linux expectations and Windows-backed Cygwin behavior.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures; preprocessor tests should confirm important constants remain available with expected values.
