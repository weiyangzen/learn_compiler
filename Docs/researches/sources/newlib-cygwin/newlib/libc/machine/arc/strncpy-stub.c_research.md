# Research: sources/newlib-cygwin/newlib/libc/machine/arc/strncpy-stub.c

Purpose: Selects the generic newlib `strncpy` implementation for ARC size or RF16 configurations.

Important APIs/data structures: Includes `../../string/strncpy.c` when active, inheriting the standard `strncpy` API.

Control flow: Pure preprocessor dispatch on `__OPTIMIZE_SIZE__`, `PREFER_SIZE_OVER_SPEED`, or `__ARC_RF16__`.

Dependencies: Generic newlib string source and the same build macros that exclude the assembly implementations.

Integration points: Complements `strncpy.S` and `strncpy-bs.S`; unlike assembly paths it does not depend on `__strncpy_bzero`.

Risks: Macro mismatch can leave no `strncpy` or duplicate implementations.

Test/build signals: Size/RF16 ARC builds should link and pass standard `strncpy` padding and truncation tests.
