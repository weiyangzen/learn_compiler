# Research: sources/uclibc-ng/libc/inet/resolv.c

## Purpose

`resolv.c is the central uClibc-ng DNS resolver and host database implementation. It contains DNS packet encode/decode helpers`, `/etc/resolv.conf and /etc/hosts handling`, `gethost* and getnameinfo` entry points, resolver state initialization, BIND-compatible name compression helpers, optional base64 routines, and low-level DNS query transport.

## Important APIs/Data Structures

- DNS wire structures: `struct resolv_header`, `struct resolv_question`, `and struct resolv_answer`.
- Resolver globals: `__nameservers`, `__nameserver`, `__searchdomains`, `__searchdomain`, `__resolv_timeout`, `__resolv_attempts`, `and __resolv_lock`.
- Core query path: `__open_nameservers`, `__close_nameservers`, `__dns_lookup`, `res_query`, `res_search`, `and res_querydomain`.
- Host APIs: `gethostbyname_r`, `gethostbyname2_r`, `gethostbyaddr_r`, `gethostent_r`, and non-reentrant wrappers.
- DNS name helpers: `dn_expand`, `dn_comp`, `ns_name_uncompress`, `ns_name_pack`, `ns_name_unpack`, `ns_skiprr`, `ns_initparse`, `ns_parserr`, `and integer helpers ns_get16/ns_put16`.
- Resolver state APIs: `res_init`, `res_ninit`, `res_nclose`, `res_close`, `__res_state`.
- Optional helpers include DNS random ID generation modes and `b64_ntop`/`b64_pton`.

## Control Flow

The resolver opens and parses nameserver/search-domain configuration under `__resolv_lock`, with localhost fallback when no configuration is found. `__dns_lookup` allocates a packet buffer, chooses a server and query ID, applies search-domain variants, encodes a DNS header and question, sends a UDP query, waits with `poll` or `select`, rejects mismatched or malformed replies, decodes answer records, follows CNAME recursion within limits, and returns the packet plus structured first-answer data.

Host lookup functions first consult `/etc/hosts`, `handle numeric address literals`, `then call __dns_lookup for A`, `AAAA`, `or PTR records and pack aliases/address lists into caller-provided buffers with alignment checks. res_query exposes raw response packets`, `while res_search implements resolver search rules around res_querydomain. res_init and res_ninit initialize _res` from the internal nameserver list and aux state; close paths release resolver state and allocated IPv6 nameserver slots.

## Dependencies

It depends on libc networking and system interfaces: sockets, `send`, `recv`, `poll/select`, `address conversion`, `file parsing for /etc/hosts` and resolv.conf, resolver headers, h_errno/errno, malloc/free, mutexes, and many uClibc feature macros for IPv4, IPv6, threads, TLS, compatibility resolver state, DNS randomization, and optional BSD resolver extensions.

## Integration Points

This file is included indirectly by many small inet selector files in the resolver family, and it exports public resolver/host APIs consumed by applications and by other libc networking code. It also integrates with `_res/__resp resolver state`, `ldso/thread-local models when configured`, `and socket wrappers such as socket`, `connect`, `send`, `and recv`.

## Risks

The largest risks are DNS packet bounds checking, pointer ownership across global resolver state protected by locks, caller buffer packing for `hostent`, CNAME recursion, malformed compression pointers, and configuration changes while lookups are running. Search-domain behavior can produce surprising names, and UDP DNS handling depends on retry and timeout settings. Feature gates can produce substantially different IPv4-only, IPv6-only, threaded, or compatibility builds.

## Test/Build Signals

Build signals are the many `L_*` selector blocks compiling only when the corresponding resolver object is requested. Runtime validation should include `/etc/hosts` hits, numeric literals, A/AAAA/PTR DNS queries, search-domain fallback, malformed packet rejection, resolver state initialization/close, and configured IPv4/IPv6 combinations.
