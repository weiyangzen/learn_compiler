# Research: sources/uclibc-ng/include/netdb.h

## Purpose
Defines network database lookup APIs for hosts, networks, services, protocols, netgroups, legacy r-commands, and POSIX address resolution.

## Important APIs/Data Structures
Exports database paths, `h_errno`, `HOST_NOT_FOUND/TRY_AGAIN errors`, `struct hostent`, `struct servent`, `struct protoent`, `struct addrinfo`, `AI_*`, `EAI_*`, `and NI_* constants. APIs include host/network/service/protocol enumeration and lookup families`, `reentrant _r variants`, `getaddrinfo()`, `freeaddrinfo()`, `gai_strerror()`, `and getnameinfo()`.

## Control Flow
Feature gates drive much of the surface: GNU adds async-related types and scope delimiters; MISC exposes many reentrant and netgroup functions; BSD exposes `rcmd`, `rexec`, `and reserved-port helpers; POSIX exposes addrinfo`.

## Dependencies
Includes `<features.h>`, `<netinet/in.h>`, `<stdint.h>`, `optional signal/time bits`, `and bits/netdb.h for database structs such as struct netent`.

## Integration Points
Central libc resolver and NSS-facing public header. It connects socket address types, `/etc/*` database files, resolver error reporting, and name/address conversion APIs.

## Risks
Non-reentrant APIs return static storage and use thread-specific `h_errno`. Feature-gated legacy APIs can create security-sensitive remote command behavior. IDN flags are disabled as unimplemented.

## Test/Build Signals
Compile tests should cover POSIX-only, MISC, BSD, GNU, and threaded/TLS `h_errno` modes. Runtime smoke tests can resolve `localhost`, enumerate services, and call `getaddrinfo()`/`getnameinfo()`.
