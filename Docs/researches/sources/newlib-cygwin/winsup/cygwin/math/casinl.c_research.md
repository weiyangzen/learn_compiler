# Research: sources/newlib-cygwin/winsup/cygwin/math/casinl.c

Purpose: Instantiates long-double complex inverse hyperbolic sine and inverse sine implementations.

Important APIs/data structures: Defines `_NEW_COMPLEX_LDOUBLE 1`, includes `complex_internal.h`, then includes `casinh.def.h` and `casin.def.h`.

Control flow: The file has no independent logic. `casinh.def.h` implements complex inverse hyperbolic sine; `casin.def.h` implements complex arcsine through `casinh`.

Dependencies: Depends on `complex_internal.h`, the two template headers, and precision-specific complex helpers such as `clog`, `csqrt`, `copysign`, and `fabs`.

Integration points: Provides `casinl` and associated long-double complex inverse hyperbolic functionality for the runtime. `cacosl` relies on `casinl` for its own implementation.

Risks: Macro setup must instantiate long-double variants consistently. Link or include-order mistakes can break the `casin` to `casinh` dependency.

Test/build signals: Build should export expected long-double complex symbols. Runtime tests should cover `casinl`/`casinhl` branch cuts, special values, identities, and interoperability with `cacosl`.
