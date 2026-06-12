# Research: sources/newlib-cygwin/newlib/libc/machine/arm/memchr-stub.c

Purpose: Provides generic `memchr` fallback for ARM targets where the assembly implementation is not selected.

Important APIs/data structures: Includes `arm-acle-compat.h` and conditionally includes `../../string/memchr.c`.

Control flow: Preprocessor dispatch: when NEON is not selected for the optimized assembly path, the generic C `memchr` is compiled.

Dependencies: Depends on ARM feature macros `__ARM_NEON__`/`__ARM_NEON` and generic newlib string source.

Integration points: Complements `memchr.S`, which emits optimized NEON and scalar ARM implementations under feature guards.

Risks: Guard mismatch can create duplicate `memchr` definitions or omit fallback coverage.

Test/build signals: Build with and without NEON feature macros; both should link one `memchr` implementation.
