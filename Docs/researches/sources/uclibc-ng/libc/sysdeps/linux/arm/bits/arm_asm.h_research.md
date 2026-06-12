# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/bits/arm_asm.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arm/bits/arm_asm.h` defines ARM assembly-mode compatibility macros for the uClibc-ng arm Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Defines macros/constants such as `_ARM_ASM_H`, `IT`, `POP_RET`, `THUMB1_ONLY`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _ARM_ASM_H`, `#ifdef __thumb2__`, `# ifdef __ASSEMBLER__`, `# if defined __ARM_ARCH_4T__ && defined __THUMB_INTERWORK__`, `#if defined(__ARM_ARCH_6M__)`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `arm` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
