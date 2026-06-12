# Research: sources/llvm-project/polly/lib/External/isl/imath_wrap/gmp_compat.c

## Purpose
`gmp_compat.c` is an isl wrapper translation unit for imath's GMP-compatibility implementation. It includes `wrap.h` before the upstream implementation so symbols are renamed into the isl namespace during compilation.

## Important APIs/Data Structures
The file declares no APIs directly. Its effective API surface is the implementation included from `../imath/gmp_compat.c`, after macro renaming by `wrap.h`.

## Control Flow
Compilation preprocesses `wrap.h`, then textual-includes the upstream `gmp_compat.c`. All control flow is inherited from the included implementation.

## Dependencies
It depends on `wrap.h` and `../imath/gmp_compat.c`. The wrapper also depends on the macro list in `wrap.h` being complete for every externally visible imath/GMP-compat symbol.

## Integration Points
This file lets isl vendor imath without exporting generic `impz_*`, `impq_*`, or GMP-compatibility symbols that might collide with another library copy.

## Risks
Textual inclusion of a C file can obscure diagnostics and dependency tracking. If `wrap.h` misses a symbol, the build may leak an unprefixed symbol or collide at link time.

## Test/Build Signals
The main signal is successful compilation and link of isl's vendored imath objects. Symbol-table inspection should show `isl_`-prefixed compatibility functions rather than unprefixed ones.
