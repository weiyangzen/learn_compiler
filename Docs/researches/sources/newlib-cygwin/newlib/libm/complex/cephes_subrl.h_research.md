# Research: sources/newlib-cygwin/newlib/libm/complex/cephes_subrl.h

## Purpose
This header declares the private Cephes-derived long double helper API used by Newlib complex math implementations. It lets tangent-family functions share stable range reduction, hyperbolic helper evaluation, and denominator-series support without exposing those helpers through public `<complex.h>`.

## Important APIs/Data Structures
The declared helper routines are `_cchshl`, `_redupil`, `_ctansl`. The header includes none visible and protects the declarations with an include guard. Pointer parameters carry paired cosh/sinh results, while complex parameters carry the precision-specific input for tangent denominator evaluation.

## Control Flow
There is no runtime control flow in this header. Preprocessor control is limited to the include guard; runtime branching lives in the matching `cephes_subr*.c` implementation and in public complex callers.

## Dependencies
The header depends on C99 complex type support for the matching precision and must stay synchronized with its implementation file. It is private to `newlib/libm/complex` and assumes consumers link the corresponding helper object into `libm`.

## Integration Points
It is included by precision-matched complex tangent, hyperbolic tangent, and inverse tangent implementations. The prototypes define the internal compile-time contract between public C99 complex functions and private numerical helpers.

## Risks
Prototype drift between this header and the implementation would break builds or miscompile calls that pass pointer outputs. Because the helper names are private underscored symbols, accidental external reliance would make future refactoring harder.

## Test/Build Signals
Successful compilation of all complex sources that include this header is the primary build signal. Numerical tests for `ctan*`, `ctanh*`, and `catan*` edge cases indirectly validate that the declarations bind to the intended helper implementation.
