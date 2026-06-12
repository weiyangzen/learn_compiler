# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/uClibc_arch_features.h

## Purpose

Advertises Xtensa architecture capabilities to generic uClibc code.

## Important APIs/Data Structures

Defines architecture feature macros for abort instruction, six-argument mmap, 64-bit syscall alignment, assembler `.set`/`.weak` support, and signed zero support.

## Control Flow

No runtime flow exists; generic code conditionally compiles based on these macros.

## Dependencies

Depends on Xtensa assembler and kernel ABI properties.

## Integration Points

Integrated with generic uClibc feature selection, syscall wrappers, math behavior, and assembly portability code.

## Risks

Wrong advertised features can select incompatible generic implementations or omit needed workarounds.

## Test/Build Signals

Signals are full libc builds that exercise feature-gated generic paths.
