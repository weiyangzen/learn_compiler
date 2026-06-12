# Research: sources/newlib-cygwin/winsup/cygwin/math/acosh.def.h

Purpose: Provides a type-generic implementation template for inverse hyperbolic cosine. The including file selects the floating type and ABI name through `complex_internal.h` macros.

Important APIs/data structures: Defines `__FLT_ABI(acosh)(__FLT_TYPE x)`. It uses `fpclassify`, `FP_NAN`, `FP_INFINITE`, `errno`, `EDOM`, `__FLT_NAN`, `__FLT_CST`, and fast math wrappers `__fast_log`/`__fast_sqrt`.

Control flow: The function rejects NaN, values below 1, and infinity by setting `errno = EDOM` and returning NaN or the original NaN. For very large finite `x > 0x1p32`, it returns `log(x) + ln(2)`. Otherwise it evaluates `log(x + sqrt((x + 1) * (x - 1)))`.

Dependencies: Includes `complex_internal.h`, `<errno.h>`, and `fastmath.h`. The template depends on includers defining floating-type macros, for example long double via `_NEW_COMPLEX_LDOUBLE`.

Integration points: `acoshl.c` includes this template to provide `acoshl`. Other precision variants can include it with different macro settings.

Risks: The visible implementation treats infinite input as domain error returning NaN, which differs from common libm expectations for `acosh(+inf)`. Accuracy near `x == 1` depends on the product formula and fast math wrappers.

Test/build signals: Tests should cover NaN, `x < 1`, `x == 1`, large finite values, infinity behavior, `errno`, and comparison against high-precision reference values.
