# Research: sources/valgrind/none/tests/solaris/resolv.c

## Purpose
Tests Solaris resolver library initialization through the reentrant resolver state API.

## Important APIs/Data Structures
`struct __res_state`, `bzero`, `res_ninit`, `printf`, and `fflush` are the important APIs.

## Control Flow
The test zeroes a resolver state, prints the pre-initialization `nscount`, calls `res_ninit`, then prints whether the post-initialization name-server count is positive.

## Dependencies
Depends on `<resolv.h>` and system resolver configuration.

## Integration Points
Integrates with Valgrind libc/network initialization handling and mirrors the non-Solaris resolver test for Solaris headers.

## Risks
The result depends on host resolver configuration. A machine without configured name servers may legitimately produce a different `nscount` signal.

## Test/Build Signals
Expected output shows `PRE stats->nscount = 0` and a booleanized post value.
