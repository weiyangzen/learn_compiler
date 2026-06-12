# Research: sources/llvm-project/polly/lib/External/isl/imath_wrap/imath.h

## Purpose
`imath.h` is the wrapper header for the core imath integer API as vendored by isl. It exposes the upstream header after applying isl symbol-renaming macros.

## Important APIs/Data Structures
The file itself has no standalone declarations. It activates `wrap.h`, then includes `../imath/imath.h`, which provides the integer API declarations under remapped names.

## Control Flow
There is no runtime control flow. The preprocessor sequence controls behavior: macro aliases are defined first, then upstream declarations are read.

## Dependencies
It depends on `wrap.h` and `../imath/imath.h`. Downstream compilation depends on those headers remaining compatible under macro substitution.

## Integration Points
Code in isl can include this wrapper to refer to `isl_mp_int_*` APIs rather than the upstream unprefixed names.

## Risks
Because the wrapper relies on macros, accidental inclusion alongside upstream imath headers can create name confusion. Changes in upstream API names require matching updates in `wrap.h`.

## Test/Build Signals
Successful compilation of users including this header and link resolution to `isl_mp_int_*` functions indicate the wrapper is working.
