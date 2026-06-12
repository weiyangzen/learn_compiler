# Research: sources/valgrind/none/tests/tls2_so.c

## Purpose
Defines a shared-object TLS variable used by the TLS regression test.

## Important APIs/Data Structures
`__thread int so_extern` guarded by `HAVE_TLS` is the important exported symbol.

## Control Flow
The file has no functions; it only contributes a TLS definition for shared-library linkage.

## Dependencies
Depends on `config.h`, TLS support, and being built into the expected shared object.

## Integration Points
Integrated by `tls.c` and `tls_so.c` as an externally visible shared-object TLS variable.

## Risks
Mismatched build modes between executable and shared object can produce missing-symbol or non-TLS behavior.

## Test/Build Signals
Successful linking into the TLS shared object is the build signal.
