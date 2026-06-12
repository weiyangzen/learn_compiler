# Research: sources/uclibc-ng/libc/inet/getservice.c

## Purpose
Implements `/etc/services` database access: service iteration and lookup by name/protocol or port/protocol.

## Important APIs/Data Structures
Exports `setservent`, `endservent`, `getservent_r`, `getservent`, `getservbyname_r`, `getservbyname`, `getservbyport_r`, `and getservbyport. Uses parser_t`, `struct servent`, `static parser/buffer state`, `servbuf_sz`, `mylock`, `token limits`, `and serv_stayopen`.

## Control Flow
`getservent_r` reads a tokenized service line, fills service name, network-byte-order port, protocol, and aliases. Name and port lookup functions restart iteration, compare primary names/aliases or port, optionally filter by protocol, and close unless stayopen is set.

## Dependencies
Depends on `<netdb.h>`, `<netinet/in.h>`, `htons`, `internal/parse_config.h`, malloc/abort, and uClibc recursive mutex support.

## Integration Points
Used by `getaddrinfo.c` when resolving service names. Selected by the inet makefile for IPv4/IPv6 builds.

## Risks
The parser tokenizes `port/proto` using `/` as a delimiter, so format changes affect field assignment. Static non-reentrant storage and stayopen state can surprise concurrent callers. Port conversion uses `atoi` then `htons`.

## Test/Build Signals
Tests should cover aliases, protocol filtering, port lookup in network byte order, buffer-too-small behavior, and stayopen iteration.
