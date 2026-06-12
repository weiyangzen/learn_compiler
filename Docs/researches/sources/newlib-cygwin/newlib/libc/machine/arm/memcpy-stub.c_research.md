# Research: sources/newlib-cygwin/newlib/libc/machine/arm/memcpy-stub.c

Purpose: Provides generic `memcpy` fallback for ARM size-optimized builds.

Important APIs/data structures: Includes `arm-acle-compat.h` and conditionally includes `../../string/memcpy.c`.

Control flow: Preprocessor-only; generic C is included when `__OPTIMIZE_SIZE__` or `PREFER_SIZE_OVER_SPEED` is defined.

Dependencies: Generic newlib `memcpy.c` and ARM optimization macros.

Integration points: Complements `memcpy.S`, which includes optimized assembly only for performance builds.

Risks: Must stay synchronized with `memcpy.S` guards to avoid duplicate or missing `memcpy`.

Test/build signals: Size-focused ARM builds should link generic `memcpy` and pass memory copy tests.
