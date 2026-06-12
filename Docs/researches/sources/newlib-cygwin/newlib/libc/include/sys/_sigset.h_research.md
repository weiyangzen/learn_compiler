# Research: sources/newlib-cygwin/newlib/libc/include/sys/_sigset.h

## Purpose
This header defines Newlib's internal signal set storage type.

## Important APIs/data structures
It typedefs `__sigset_t` as `unsigned long`.

## Control flow
Only the include guard controls the declaration.

## Dependencies
There are no includes.

## Integration points
Signal headers use `__sigset_t` to define public `sigset_t` and signal-mask structures. `machine/setjmp.h` uses `sigset_t` storage when building `sigjmp_buf`.

## Risks
An `unsigned long` signal set constrains the number of directly representable signals. Changing it affects ABI layout for signal sets and jump buffers.

## Test/build signals
Compile tests should cover `sigset_t` operations. Runtime tests should add/remove signals at the highest supported signal numbers.
