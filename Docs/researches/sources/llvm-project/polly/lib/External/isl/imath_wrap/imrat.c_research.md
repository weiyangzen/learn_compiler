# Research: sources/llvm-project/polly/lib/External/isl/imath_wrap/imrat.c

## Purpose
`imrat.c` compiles imath's rational-number implementation inside isl's namespace. It is a wrapper translation unit around the upstream `imrat.c`.

## Important APIs/Data Structures
No APIs are declared directly in this file. The effective functions and rational structures come from `../imath/imrat.c` after `wrap.h` remaps `mp_rat_*` and related names.

## Control Flow
The file's compile-time flow is `#include "wrap.h"` followed by textual inclusion of the upstream implementation. Runtime control flow is inherited from the rational arithmetic implementation.

## Dependencies
It depends on `wrap.h` and `../imath/imrat.c`, and indirectly on the core imath integer implementation used by rationals.

## Integration Points
It allows isl to build rational arithmetic support without exporting upstream imath's generic rational symbols.

## Risks
The wrapper depends on complete macro coverage for rational APIs. Any upstream symbol not renamed can leak into the global namespace.

## Test/Build Signals
Successful build/link and symbol inspection for `isl_mp_rat_*` functions are the clearest signals. Runtime rational tests through isl or imath compatibility APIs exercise the included implementation.
