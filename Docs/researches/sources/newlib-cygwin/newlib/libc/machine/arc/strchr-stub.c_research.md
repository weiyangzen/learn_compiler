# Research: sources/newlib-cygwin/newlib/libc/machine/arc/strchr-stub.c

Purpose: Supplies the generic C `strchr` implementation for ARC configurations where optimized assembly is disabled.

Important APIs/data structures: No wrapper function is written directly. The file conditionally includes `../../string/strchr.c`, inheriting the generic newlib `strchr` API and behavior.

Control flow: Entirely preprocessor-driven: size-optimized, prefer-size, or RF16 builds include generic C; performance builds defer to assembly files.

Dependencies: Depends on generic newlib string source and the same optimization/feature macros used by the assembly guards.

Integration points: Prevents gaps in libc symbol coverage when `strchr.S`, `strchr-bs.S`, or `strchr-bs-norm.S` are not compiled.

Risks: Guard drift can create duplicate symbols or missing `strchr` in unusual ARC configurations.

Test/build signals: Link and run string tests under `__OPTIMIZE_SIZE__`, `PREFER_SIZE_OVER_SPEED`, and `__ARC_RF16__` builds.
