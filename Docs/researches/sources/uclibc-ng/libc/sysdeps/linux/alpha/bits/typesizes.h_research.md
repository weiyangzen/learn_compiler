# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/bits/typesizes.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/bits/typesizes.h` defines uClibc public type-size selections for the uClibc-ng alpha Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Defines macros/constants such as `_BITS_TYPESIZES_H`, `__DEV_T_TYPE`, `__UID_T_TYPE`, `__GID_T_TYPE`, `__INO_T_TYPE`, `__INO64_T_TYPE`, `__MODE_T_TYPE`, `__NLINK_T_TYPE`, `__OFF_T_TYPE`, `__OFF64_T_TYPE`, `__PID_T_TYPE`, `__RLIM_T_TYPE`, `__RLIM64_T_TYPE`, `__BLKCNT_T_TYPE`, `__BLKCNT64_T_TYPE`, `__FSBLKCNT_T_TYPE`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _BITS_TYPES_H`, `#ifndef _BITS_TYPESIZES_H`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
- ABI checks should compare structure sizes, alignments, field offsets, and constant values against kernel headers or known target baselines.
