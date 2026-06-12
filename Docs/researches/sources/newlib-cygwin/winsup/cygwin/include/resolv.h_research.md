# Research: sources/newlib-cygwin/winsup/cygwin/include/resolv.h

## Purpose
Declares resolver configuration state, DNS resolver option flags, hooks, symbol tables, and resolver library entry points.

## Important APIs/Data Structures
Important declarations include functions `__h_errno_set`, `__res_state`, `fp_nquery`, `fp_query`, `hostalias`, `p_query`, `res_close`, `res_init`, `res_isourserver`, `res_mkquery`, `res_query`, `res_querydomain`, `res_search`, `res_send`, `res_sendsigned`, `res_hnok`, and 59 more; structs `__res_state`, `res_sym`, `__res_state_ext`, `sockaddr_in`, `in_addr`, `sockaddr_in6`, `res_sockaddr_union`; typedefs `res_sendhookact`, `res_state`; and macros/constants `__RES`, `RES_SET_H_ERRNO(r,x)`, `MAXNS`, `MAXDFLSRCH`, `MAXDNSRCH`, `LOCALDOMAINPARTS`, `RES_TIMEOUT`, `MAXRESOLVSORT`, `RES_MAXNDOTS`, `RES_MAXRETRANS`, `RES_MAXRETRY`, `RES_DFLRETRY`, `RES_MAXTIME`, `nsaddr`, `RES_F_VC`, `RES_F_CONN`, `RES_F_EDNS0ERR`, `RES_EXHAUSTIVE`, and 102 more. The header role is standard Unix/POSIX compatibility include, C/C++ linkage guarded declarations, function prototype provider, ABI data-layout provider, large macro constant namespace.

## Control Flow
At compile time, the include path enters through the `_RESOLV_H_` guard; then imports `sys/param.h`, `sys/bitypes.h`, `sys/types.h`, `sys/cdefs.h`, `sys/socket.h`, `stdio.h`, and 2 more before exposing local declarations; conditional blocks gate declarations on `_RESOLV_H_`, `!defined(__CYGWIN__) && ((!defined(BSD)) || (BSD < 199306))`, `_PATH_RESCONF`, `IN6ADDR_ANY_INIT`, `ISC_ALIGN64`, and 3 more; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `sys/param.h`, `sys/bitypes.h`, `sys/types.h`, `sys/cdefs.h`, `sys/socket.h`, `stdio.h`, `arpa/nameser.h`, `netinet/in.h`; socket address, protocol, and byte-order definitions.

## Integration Points
Integrates with the Cygwin socket layer, libc networking APIs, and source compatibility for BSD/Linux networking consumers that include the standard header names.

## Risks
structure and typedef changes can break ABI or binary compatibility; macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds; protocol constants must match BSD/Linux expectations and Windows-backed Cygwin behavior.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures; preprocessor tests should confirm important constants remain available with expected values; networking smoke tests should compile and exercise representative socket/address APIs.
