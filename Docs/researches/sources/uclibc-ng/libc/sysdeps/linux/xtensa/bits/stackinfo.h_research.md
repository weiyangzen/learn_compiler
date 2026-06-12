# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/stackinfo.h

## Purpose

Declares Xtensa stack growth direction for generic libc stack/unwind code.

## Important APIs/Data Structures

Defines `_STACKINFO_H` and `_STACK_GROWS_DOWN`.

## Control Flow

No runtime flow exists; generic code branches at compile time on stack direction.

## Dependencies

Depends on Xtensa ABI convention that stacks grow downward.

## Integration Points

Integrated with pthread stack handling, alloca/unwind checks, and jmpbuf unwind macros.

## Risks

A wrong stack direction would invert overflow/unwind comparisons throughout libc.

## Test/Build Signals

Signals are compile-time use by stack-sensitive code and runtime stack/unwind tests.
