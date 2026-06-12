# Research: sources/valgrind/none/tests/resolv.c

## Purpose
This small test observes resolver initialization by printing `_res.nscount` before and after `res_init()`.

## Important APIs/data structures
The central data structure is libc's global resolver state `_res`, specifically `_res.nscount`. The post value is normalized to a boolean expression `(_res.nscount > 0)`.

## Control flow
`main()` prints the pre-initialization name-server count, flushes stdout, calls `res_init()`, prints whether the post count is positive, flushes again, and returns.

## Dependencies
It depends on libc resolver support, `<resolv.h>`, networking configuration such as `/etc/resolv.conf`, and standard I/O.

## Integration points
The test exercises Valgrind's interaction with libc resolver initialization and any associated system calls or allocations.

## Risks
The pre value and availability of configured name servers are environment-sensitive. Normalizing the post value reduces but does not remove dependency on resolver configuration.

## Test/build signals
Expected output contains `PRE _res.nscount = ...` and `POST _res.nscount = 0/1`. Abnormal exit or Valgrind diagnostics during `res_init` are regression indicators.
