# Research: sources/uclibc-ng/include/tgmath.h

## Purpose

`sources/uclibc-ng/include/tgmath.h maps generic math calls such as sin`, `pow`, `fabs`, and complex variants onto float, double, long double, or complex implementations selected by expression type. In this subset it should be read as part of the C99 type-generic math macros surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _TGMATH_H 1`
- `#define acos(Val) __TGMATH_UNARY_REAL_IMAG (Val, acos, cacos)`
- `#define asin(Val) __TGMATH_UNARY_REAL_IMAG (Val, asin, casin)`
- `#define atan(Val) __TGMATH_UNARY_REAL_IMAG (Val, atan, catan)`
- `#define atan2(Val1, Val2) __TGMATH_BINARY_REAL_ONLY (Val1, Val2, atan2)`
- `#define cos(Val) __TGMATH_UNARY_REAL_IMAG (Val, cos, ccos)`
- `#define sin(Val) __TGMATH_UNARY_REAL_IMAG (Val, sin, csin)`
- `#define tan(Val) __TGMATH_UNARY_REAL_IMAG (Val, tan, ctan)`

## Control Flow

The first control stage is the include guard or local guard macro (`_TGMATH_H)`, `preventing duplicate declarations in large include graphs. Feature-test branches such as __USE_GNU`, `__USE_MISC`, `__USE_XOPEN` select which typedefs, aliases, or extension prototypes become visible. Most behavior is compile-time macro expansion, so caller code receives constants, type-generic dispatch, or pointer manipulation rather than callable functions.

## Dependencies

Direct dependencies are: `#include <math.h>`, `#include <complex.h>`.

## Integration Points

It layers on top of `<math.h>` and `<complex.h>` and is used by C99 code that wants standard type-generic math syntax. A compiler or analyzer must treat many apparent function names as preprocessor dispatch macros.

## Risks

The type dispatch depends on compiler builtins and macro argument typing. Incorrect expansion can choose the wrong precision, drop complex handling, or evaluate arguments in unexpected contexts. This is a common parser stress point because it deliberately redefines familiar math identifiers.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<tgmath.h>` under the target uClibc-ng configuration; use macro expansion tests because this header's behavior is primarily compile-time.
