# Research: sources/valgrind/none/tests/res_search.c

## Purpose
This resolver test checks `res_search` behavior after resolver initialization, with the active path calling it from a separate pthread.

## Important APIs/data structures
`fn()` receives a domain string, allocates an 8000-byte DNS response buffer, and calls `res_search(dn, 1, 1, buff, 8000)`. `main()` touches `_res.options` and calls `res_init()`.

## Control flow
`main()` requires one domain argument. It enables `RES_DEBUG`, initializes resolver state, creates one thread running `fn(argv[1])`, joins it, and exits. A disabled `#else` block contains the same lookup inline in the main thread.

## Dependencies
The file depends on libc resolver headers and libraries, pthreads, DNS/network configuration, and the global `_res` resolver state.

## Integration points
It tests Valgrind behavior around resolver state used across threads, including any libc resolver allocations, TLS, and debug output.

## Risks
DNS availability and domain choice can make output environment-dependent. Resolver internals differ across libc implementations, and `_res` is a libc-specific interface.

## Test/build signals
A run prints either `Success!` or `Error: res_search()` after thread execution. Crashes, data races surfaced by tooling, or resolver-state corruption are the important failure signals.
