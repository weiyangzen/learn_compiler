# Research: sources/newlib-cygwin/winsup/cygwin/libc/minires.c

## Purpose

`minires.c` implements Cygwin's synchronous minimal resolver, including resolver-state initialization, DNS packet construction, UDP/TCP transport, search-domain behavior, and domain-name compression helpers.

## Important APIs/Data Structures

Public resolver APIs include `__res_state`, `res_ninit`, `res_init`, `res_nclose`, `res_close`, `res_nsend`, `res_send`, `res_nmkquery`, `res_mkquery`, `res_nquery`, `res_query`, `res_nquerydomain`, `res_querydomain`, `res_nsearch`, `res_search`, `dn_expand`, `dn_comp`, `dn_skipname`, and `dn_length1`. Important state is `struct __res_state`, with Cygwin-specific aliases for socket fd, pid, OS query hook, and OS-query enablement.

## Control Flow

`res_ninit` resets state, parses `/etc/resolv.conf`, calls `get_dns_info`, assigns server ports, and seeds the DNS transaction ID. `res_nsend` initializes if needed, delegates to `os_query` when installed, otherwise opens a nonblocking UDP socket, rotates nameservers, flushes stale replies, sends the query, validates replies, retries on timeout or unexpected packets, and retries through TCP on truncation. Query helpers build DNS packets and apply search suffixes. Name helpers compress and expand DNS labels.

## Dependencies

Dependencies are `minires.h`, Cygwin socket wrappers, resolver constants from `<resolv.h>` and `<arpa/nameser.h>`, `cygwin_inet_addr`, `/etc/resolv.conf`, `get_dns_info`, `select`, `sendto`, `recvfrom`, `dn_comp`, and `dn_expand`.

## Integration Points

This file is the resolver core used by Cygwin network name-service code. It integrates with `minires-os-if.c` through the `os_query_t` hook and with `inet_addr.c` for IPv4 nameserver parsing.

## Risks

Risks include global resolver state, a static shared current-server selector, fork-sensitive socket reuse, DNS spoofing mitigations that can turn unexpected packets into `TRY_AGAIN`, fixed IPv4 nameserver transport, and careful buffer bounds in compression/expansion code.

## Test/Build Signals

Build signals are successful libc resolver linkage with Cygwin socket wrappers. Tests should cover resolv.conf parsing, option parsing, no-server errors, OS-query delegation, UDP success, timeout/retry, TCP fallback on truncation, search suffixes, invalid names, and compression pointer validation.
