# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/bits/hwcap.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arm/bits/hwcap.h` defines ARM hardware-capability bit definitions for the uClibc-ng arm Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Defines macros/constants such as `HWCAP_ARM_SWP`, `HWCAP_ARM_HALF`, `HWCAP_ARM_THUMB`, `HWCAP_ARM_26BIT`, `HWCAP_ARM_FAST_MULT`, `HWCAP_ARM_FPA`, `HWCAP_ARM_VFP`, `HWCAP_ARM_EDSP`, `HWCAP_ARM_JAVA`, `HWCAP_ARM_IWMMXT`, `HWCAP_ARM_CRUNCH`, `HWCAP_ARM_THUMBEE`, `HWCAP_ARM_NEON`, `HWCAP_ARM_VFPv3`, `HWCAP_ARM_VFPv3D16`, `HWCAP_ARM_TLS`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#if !defined (_SYS_AUXV_H) && !defined (_LINUX_ARM_SYSDEP_H)`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `arm` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
