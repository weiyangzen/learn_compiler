# Research: sources/newlib-cygwin/newlib/libc/machine/arm/memcpy.S

Purpose: Selects the correct ARM `memcpy` assembly implementation.

Important APIs/data structures: Does not define a body directly; includes either `memcpy-armv7a.S` or `memcpy-armv7m.S` when not optimizing for size.

Control flow: Preprocessor dispatch: size/prefer-size builds leave implementation to `memcpy-stub.c`; ARMv7-A includes the A-profile file; ARMv7-M includes the M-profile file.

Dependencies: Includes `arm-acle-compat.h` and depends on `__OPTIMIZE_SIZE__`, `PREFER_SIZE_OVER_SPEED`, `__ARM_ARCH_7A__`, and `__ARM_ARCH_7M__`.

Integration points: Central standard `memcpy` selector for ARM machine libc.

Risks: Targets outside the explicit ARMv7-A/M guards need fallback coverage; guard drift with `memcpy-stub.c` can break symbols.

Test/build signals: Build size, ARMv7-A, ARMv7-M, and other ARM configurations and verify exactly one `memcpy` definition.
