# Research: sources/valgrind/helgrind/tests/getaddrinfo.c

## Purpose
This test stresses concurrent `getaddrinfo` usage to catch false races or libc resolver issues under Helgrind.

## Important APIs/Data Structures
`struct data` pairs a hostname with a `struct addrinfo *res`. `threaddat[]` contains several real hostnames and one bogus hostname. The thread array has one pthread per entry.

## Control Flow
`main()` creates one resolver thread per hostname. Each `resolve()` calls `getaddrinfo` into its own result slot. `main()` joins every thread and frees non-null results.

## Dependencies
The file depends on pthreads, `<netdb.h>`, socket types, DNS/network resolver behavior, and `freeaddrinfo`.

## Integration Points
`Makefile.am` builds it only under `HAVE_GETADDRINFO`. It validates Helgrind behavior around libc resolver internals and thread-safe name resolution.

## Risks
Runtime can depend on DNS/network configuration, but the test does not assert success for any hostname. Passing `NULL` to `freeaddrinfo` is avoided for musl compatibility.

## Test/Build Signals
Successful exit under Helgrind without unexpected resolver false positives or crashes is the main signal.
