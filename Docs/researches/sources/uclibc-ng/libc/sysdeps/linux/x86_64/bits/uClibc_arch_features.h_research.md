# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/bits/uClibc_arch_features.h

## Purpose

`bits/uClibc_arch_features.h` records x86_64 architecture capability switches consumed by common uClibc code.

## Important APIs and Data Structures

Visible declarations include macros `_BITS_UCLIBC_ARCH_FEATURES_H`, `__UCLIBC_ABORT_INSTRUCTION__`, `__UCLIBC_MMAP_HAS_6_ARGS__`, `__UCLIBC_HAVE_ASM_SET_DIRECTIVE__`, `__UCLIBC_HAVE_ASM_WEAK_DIRECTIVE__`, `__UCLIBC_HAVE_ASM_CFI_DIRECTIVES__`, `__UCLIBC_HAVE_SIGNED_ZERO__`, types or tagged layouts none detected, functions none detected, and assembly/public labels none detected. Direct include inputs are none detected.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the architecture feature flags for syscalls, assembly directives, signed zero, mmap, and legacy kernel behavior visible to libc internals or applications; notable gates are `_BITS_UCLIBC_ARCH_FEATURES_H`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the x86_64 Linux ABI, compiler preprocessing, and local include inputs none detected. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng x86_64 sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

These macros steer common code at compile time. A wrong capability flag can select an implementation path that assembles but is not valid for the target ABI.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
