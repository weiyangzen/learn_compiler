# Research: sources/uclibc-ng/libc/inet/getnet.c

## Purpose
Implements `/etc/networks` database access: iteration, lookup by name, lookup by network number, and reentrant variants.

## Important APIs/Data Structures
Exports `setnetent`, `endnetent`, `getnetent_r`, `getnetent`, `getnetbyname_r`, `getnetbyname`, `getnetbyaddr_r`, `and getnetbyaddr. Uses parser_t`, `struct netent`, `static parser/buffer state`, `recursive mutex mylock`, `token limits`, `and getaddrinfo` for numeric network parsing.

## Control Flow
The set/end functions open and close `_PATH_NETWORKS`. Reentrant iteration validates buffer layout, opens the parser if needed, tokenizes one line, fills `struct netent`, and returns errno-style status. Lookup functions restart iteration, scan names/aliases or numeric network/type, and close unless stayopen is set.

## Dependencies
Depends on `<netdb.h>`, `inet address structures`, `internal/parse_config.h`, `getaddrinfo`, `freeaddrinfo`, malloc/abort for non-reentrant buffers, and uClibc mutex macros.

## Integration Points
Selected by the inet makefile for IPv4/IPv6 builds. Shares parsing conventions with protocol and service database implementations.

## Risks
The static non-reentrant buffer is process-global. IPv6 network parsing is explicitly not implemented in the visible conditional block. The code assumes `getaddrinfo` succeeds before dereferencing its result.

## Test/Build Signals
Tests should cover buffer-too-small `ERANGE`, missing file `ENOENT`, aliases, stayopen behavior, IPv4 network parsing, and lookup cleanup across repeated calls.
