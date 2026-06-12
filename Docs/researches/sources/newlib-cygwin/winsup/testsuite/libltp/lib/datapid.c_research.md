# Research: sources/newlib-cygwin/winsup/testsuite/libltp/lib/datapid.c

## Purpose
Implements a legacy PID-and-offset data pattern for platforms with 64-bit words, while returning unsupported behavior on normal non-CRAY builds such as Cygwin.

## Important APIs/data structures
Defines `LOWER16BITS`, `LOWER32BITS`, `NBPBYTE`, static `Errmsg`, `datapidgen`, `datapidchk`, and optional `UNIT_TEST`; CRAY paths encode PID bits and file offsets into words.

## Control flow
Under `CRAY`, generation and checking handle partial leading words, full words, and trailing partial words based on file offset; outside `CRAY`, `datapidgen` returns -1 and `datapidchk` reports unsupported behavior.

## Dependencies
Depends on `<stdio.h>`, `<sys/param.h>`, optional `<unistd.h>/<stdlib.h>`, and platform macros such as `CRAY` and `NBPW`.

## Integration points
Included in `libltp.a` to preserve compatibility with imported LTP sources even though Cygwin likely uses the unsupported path.

## Risks
Most logic is inactive on Cygwin; any test expecting real `datapid` patterns must skip or handle unsupported status. The CRAY path relies on word-size and layout assumptions.

## Test/build signals
Build signal is compilation into `libltp.a`; runtime signal on Cygwin is explicit unsupported behavior.
