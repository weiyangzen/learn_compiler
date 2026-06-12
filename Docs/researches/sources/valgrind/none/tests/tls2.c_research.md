# Research: sources/valgrind/none/tests/tls2.c

## Purpose
Defines an executable-side external TLS variable used by `tls.c`.

## Important APIs/Data Structures
`__thread int static_extern` guarded by `HAVE_TLS` is the only data structure.

## Control Flow
There is no runtime control flow; the file contributes a TLS symbol at link time.

## Dependencies
Depends on `config.h` and compiler TLS support.

## Integration Points
Integrated by `tls.c` through `extern __thread int static_extern` to verify cross-translation-unit TLS in the main executable.

## Risks
If TLS is disabled, the file emits no symbol, so build rules must match the same `HAVE_TLS` setting across all TLS sources.

## Test/Build Signals
Build/link success and absence of TLS mismatch output in `tls.c` are the signals.
