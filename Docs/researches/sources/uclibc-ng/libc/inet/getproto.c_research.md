# Research: sources/uclibc-ng/libc/inet/getproto.c

## Purpose
Implements `/etc/protocols` database access for protocol iteration and lookup by name or number.

## Important APIs/Data Structures
Exports `setprotoent`, `endprotoent`, `getprotoent_r`, `getprotoent`, `getprotobyname_r`, `getprotobyname`, `getprotobynumber_r`, `and getprotobynumber. Uses parser_t`, `struct protoent`, `static parser/buffer state`, `mylock`, `token limits`, `and proto_stayopen`.

## Control Flow
The parser opens `_PATH_PROTOCOLS`, `getprotoent_r` tokenizes one protocol line into name, number, and aliases, and lookup functions restart iteration and scan until they find a matching primary name, alias, or protocol number.

## Dependencies
Depends on `<netdb.h>`, `internal/parse_config.h`, `atoi`, malloc/abort for the non-reentrant buffer, and uClibc recursive mutex support.

## Integration Points
Used directly by applications and by `getaddrinfo.c` service/type filtering. Selected by `libc/inet/Makefile.in` when IPv4 or IPv6 support is enabled.

## Risks
Static state makes non-reentrant calls unsafe across threads except for internal locking around parser access. Numeric parsing uses `atoi`, so malformed numbers depend on parser filtering rather than strong conversion checks.

## Test/Build Signals
Tests should cover iteration, aliases, lookup by number, stayopen behavior, small reentrant buffers, and missing `/etc/protocols`.
