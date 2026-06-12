# Research: sources/uclibc-ng/libc/inet/getaddrinfo.c

## Purpose
Implements `getaddrinfo` and `freeaddrinfo`, including local UNIX-domain handling, IPv4/IPv6 address resolution, service-name resolution, address-family filtering, and configurable IPv4/IPv6 result precedence.

## Important APIs/Data Structures
Public APIs are `getaddrinfo and freeaddrinfo. Important internals include struct gaih_service`, `struct gaih_typeproto`, `struct gaih`, `gaih_local`, `gaih_inet_serv`, `gaih_inet`, `__check_pf`, `addrconfig`, `__gai_conf_parse`, `gaih_inet_typeproto`, `__gai_precedence`, `struct addrinfo`, `struct sockaddr_in`, `struct sockaddr_in6`, `struct sockaddr_un`, and ifaddr/protocol/service helpers.

## Control Flow
`getaddrinfo` validates hints, normalizes default flags, selects a family handler, resolves service data, resolves local or inet names, filters by requested socket type/protocol/family, builds a linked list of `addrinfo` results, and returns EAI status. `gaih_inet` handles numeric hosts, hosts database/resolver lookups, wildcard/passive addresses, and IPv4/IPv6 ordering. `freeaddrinfo` walks and frees the result list.

## Dependencies
Depends on resolver APIs, host/service/protocol database APIs, `ifaddrs for address-configuration checks`, `sockets address structures`, `/etc/gai.conf parsing through internal/parse_config.h`, and feature macros such as IPv6 support.

## Integration Points
Selected by `libc/inet/Makefile.in for IPv4 or IPv6 builds. It is used by hostid.c`, `getnet.c`, applications, and other libc networking APIs that need protocol-independent address lookup.

## Risks
Address ordering and `AI_ADDRCONFIG` behavior are configuration-sensitive. Memory ownership spans linked `addrinfo` nodes and embedded socket addresses, so error cleanup must remain exact. Resolver/database differences can produce subtle compatibility changes.

## Test/Build Signals
Tests should cover numeric host/service, NULL host with passive/non-passive flags, IPv4-only, IPv6-enabled, `AI_ADDRCONFIG`, `UNIX-domain names`, `service protocol filtering`, `/etc/gai.conf precedence`, `error cleanup`, `and freeaddrinfo`.
