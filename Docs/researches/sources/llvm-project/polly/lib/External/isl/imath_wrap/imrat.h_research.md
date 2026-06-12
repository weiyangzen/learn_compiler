# Research: sources/llvm-project/polly/lib/External/isl/imath_wrap/imrat.h

## Purpose
`imrat.h` is the wrapper header for imath rational arithmetic declarations under isl-prefixed names.

## Important APIs/Data Structures
The file includes `wrap.h`, then `../imath/imrat.h`. It does not define its own declarations; upstream rational types and functions are exposed after macro renaming.

## Control Flow
No runtime code exists. The preprocessor ensures `mp_rat_*` and related identifiers are rewritten before the upstream header is processed.

## Dependencies
It depends on `wrap.h` and `../imath/imrat.h`, and indirectly on the wrapped integer API used by rational numbers.

## Integration Points
This header is the include adapter for isl code that needs vendored imath rational APIs while preserving namespace isolation.

## Risks
As with the other wrapper headers, include order and macro completeness are the main risks. Upstream header changes can require synchronized updates to `wrap.h`.

## Test/Build Signals
Consumers should compile against `isl_mp_rat_*` declarations and link against the wrapper object built from `imrat.c`.
