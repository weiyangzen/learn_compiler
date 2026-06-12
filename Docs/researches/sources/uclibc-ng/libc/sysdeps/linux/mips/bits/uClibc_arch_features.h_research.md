# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/bits/uClibc_arch_features.h

## Purpose

This header records mips architecture capability macros used by generic uClibc code to select optimized or ABI-correct implementations.

## Important APIs and Data Structures

Macros: `_BITS_UCLIBC_ARCH_FEATURES_H`, `__UCLIBC_ABORT_INSTRUCTION__`, `__UCLIBC_MMAP_HAS_6_ARGS__`, `__UCLIBC_SYSCALL_ALIGN_64BIT__`, `__UCLIBC_HAVE_ASM_WEAK_DIRECTIVE__`, `__UCLIBC_HAVE_SIGNED_ZERO__`.; typedefs: none declared; structs: none declared; function declarations: none declared

## Control Flow

There is no executable flow. The preprocessor advertises features such as abort instructions, mmap argument count, 64-bit syscall alignment, weak/set assembler directives, or floating-point signed-zero support.

## Dependencies

It depends on architecture assembler/compiler capabilities and, for MIPS, ABI definitions from `sgidefs.h`.

## Integration Points

It integrates architecture knowledge into generic libc code, syscall wrappers, math behavior, and build-time conditional compilation.

## Risks

Overstating a feature can select code the toolchain cannot assemble or an ABI the kernel does not support. Understating a feature can disable required optimizations or compatibility paths.

## Test/Build Signals

Build signals are configuration builds that include this header across libc. Runtime signals include abort instruction behavior, mmap syscall behavior, and math conformance where relevant.
