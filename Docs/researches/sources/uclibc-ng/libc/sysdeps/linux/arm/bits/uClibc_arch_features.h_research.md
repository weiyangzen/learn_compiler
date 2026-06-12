# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/bits/uClibc_arch_features.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arm/bits/uClibc_arch_features.h` defines uClibc architecture feature-selection macros for the uClibc-ng arm Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<bits/uClibc_config.h>`.
- Defines macros/constants such as `_BITS_UCLIBC_ARCH_FEATURES_H`, `__UCLIBC_ABORT_INSTRUCTION__`, `__UCLIBC_SYSCALL_ALIGN_64BIT__`, `__UCLIBC_BROKEN_CREATE_MODULE__`, `__UCLIBC_HAVE_ASM_SET_DIRECTIVE__`, `__UCLIBC_HAVE_ASM_WEAK_DIRECTIVE__`, `__UCLIBC_HAVE_SIGNED_ZERO__`, `__ARM_ARCH`, `__need_uClibc_config_h`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _BITS_UCLIBC_ARCH_FEATURES_H`, `#ifdef __ARM_EABI__`, `#ifndef __ARM_ARCH`, `# ifdef __ARM_ARCH_2__`, `# elif defined (__ARM_ARCH_3__) || defined (__ARM_ARCH_3M__)`, `# elif defined (__ARM_ARCH_4__) || defined (__ARM_ARCH_4T__)`, `# elif defined (__ARM_ARCH_5__) || defined (__ARM_ARCH_5E__) \`, `# elif defined (__ARM_ARCH_6__) || defined(__ARM_ARCH_6J__) \`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<bits/uClibc_config.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `arm` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
- ABI checks should compare structure sizes, alignments, field offsets, and constant values against kernel headers or known target baselines.
