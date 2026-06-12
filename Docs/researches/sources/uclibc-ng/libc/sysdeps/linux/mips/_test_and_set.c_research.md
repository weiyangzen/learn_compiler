# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/_test_and_set.c

## Purpose

This file forces out-of-line definitions for MIPS test-and-set helpers that are otherwise provided as extern inline functions in `sys/tas.h`.

## Important APIs and Data Structures

The key mechanism is defining `_EXTERN_INLINE` and `__USE_EXTERN_INLINES` before including `sys/tas.h`, causing real function bodies for the inline test-and-set API to be emitted.

## Control Flow

There is no local algorithm beyond preprocessor control: the include of `sys/tas.h` expands the architecture-specific atomic/test-and-set implementations into this translation unit.

## Dependencies

It depends on `<features.h>` and `sys/tas.h`, plus compiler support for the inline/extern-inline model expected by uClibc.

## Integration Points

It integrates MIPS low-level locking primitives with callers that need linkable function symbols instead of only inline expansions.

## Risks

Changing inline semantics or feature macros can produce duplicate definitions or missing symbols. Correctness depends on `sys/tas.h` using proper MIPS atomic instructions or syscall fallbacks.

## Test/Build Signals

Build signals are symbol emission without duplicate-definition warnings. Runtime signals are locks using test-and-set behaving atomically under threaded or signal-interleaved tests.
