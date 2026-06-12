# Research: sources/llvm-project/polly/lib/External/isl/imath_wrap/imath.c

## Purpose
`imath.c` is the isl wrapper translation unit for the core imath integer implementation. It compiles the upstream implementation under isl-prefixed symbol names.

## Important APIs/Data Structures
The file directly contains only two includes. The real functions and integer data structures come from `../imath/imath.c`, with identifiers remapped by macros in `wrap.h`.

## Control Flow
Runtime behavior is entirely inherited from the included core imath implementation. At compile time, `wrap.h` rewrites exported `mp_int_*` and related result names before `../imath/imath.c` is included.

## Dependencies
It depends on `wrap.h` and the upstream `../imath/imath.c`. The macro mapping in `wrap.h` is critical for all externally linked functions.

## Integration Points
This file is part of isl's vendored arbitrary-precision integer backend. It integrates upstream imath while avoiding symbol collisions with other copies of imath.

## Risks
Textually including an implementation file ties the wrapper to upstream source layout. Missing or stale macro mappings can produce mixed prefixed/unprefixed objects.

## Test/Build Signals
Successful compilation and link of isl's imath wrapper object are the primary signals. Link-map or `nm` inspection should show `isl_mp_int_*` symbols.
