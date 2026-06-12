# Research: sources/newlib-cygwin/winsup/testsuite/libltp/lib/dataascii.c

## Purpose
Implements deterministic ASCII pattern generation and checking for LTP I/O tests.

## Important APIs/data structures
Defines default `CHARS`, `CHARS_SIZE`, static `Errmsg[80]`, `dataasciigen`, `dataasciichk`, and optional `UNIT_TEST` main.

## Control flow
Both functions choose the default or caller-provided character list, compute `total = offset + bsize`, and map each file offset through `cnt % chars_size`; the checker returns the first failing offset or -1 after writing a success message.

## Dependencies
Depends on `<stdio.h>`, `<string.h>`, and `dataascii.h`; optional unit test uses malloc/stdlib.

## Integration points
Built into `libltp.a` for tests needing offset-stable ASCII data across multiple writers and readers.

## Risks
Custom empty character lists cause modulo by zero, static `Errmsg` is not thread-safe, and `int` offset/size arithmetic can overflow.

## Test/build signals
Listed in `libltp_a_SOURCES`; optional `UNIT_TEST` provides standalone sanity checks.
