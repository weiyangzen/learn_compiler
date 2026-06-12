# Research: sources/uclibc-ng/include/resolv.h

## Purpose

`resolv.h` declares the BSD/BIND resolver state structure, DNS resolver option flags, name compression helpers, and resolver query APIs used by libc and DNS-aware applications.

## Important APIs and Data Structures

Important data structures are `struct __res_state`, `res_state`, `hook typedefs`, `and struct res_sym. Constants include name-server/search limits`, `retry/time values`, `_PATH_RESCONF`, `resolver option flags (RES_INIT`, `RES_RECURSE`, `RES_DNSRCH`, `etc.)`, `print flags`, `and aliases mapping public names to internal __res_*/__dn_*` symbols.

## Control Flow

Control flow is mostly preprocessor-driven. `__need_res_state` permits exposing just resolver state. Full inclusion declares `_res` via `__res_state()`, resolver initialization/query/search helpers, DNS name compression/expansion helpers, optional base64 helpers, and internal `_LIBC` TLS handling for resolver state.

## Dependencies

Dependencies include `<sys/types.h>`, `<netinet/in.h>`, `and`, `for full inclusion`, `<sys/param.h>`, `<sys/cdefs.h>`, `<stdio.h>`, `and <arpa/nameser.h>`.

## Integration Points

It integrates with libc name service code, `gethostby*`-style lookup paths, DNS utilities, and applications directly using resolver APIs.

## Risks

Risks include ABI compatibility of `struct __res_state`, optional IPv6/compat fields, thread-local resolver state differences, and declarations for APIs that may be configured out or disabled.

## Test and Build Signals

Signals are compiling resolver clients, testing `res_init`, `res_query`, `dn_comp`, `dn_expand`, `and checking threaded builds for correct _res` isolation.
