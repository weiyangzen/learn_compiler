# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/fpu_control.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/fpu_control.h` defines FPU control-word defaults and accessor macros for the uClibc-ng alpha Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<features.h>`.
- Defines macros/constants such as `_ALPHA_FPU_CONTROL_H`, `_FPU_MASK_IM`, `_FPU_MASK_DM`, `_FPU_MASK_ZM`, `_FPU_MASK_OM`, `_FPU_MASK_UM`, `_FPU_MASK_PM`, `_FPU_EXTENDED`, `_FPU_DOUBLE`, `_FPU_SINGLE`, `_FPU_RC_NEAREST`, `_FPU_RC_DOWN`, `_FPU_RC_UP`, `_FPU_RC_ZERO`, `_FPU_RESERVED`, `_FPU_DEFAULT`.
- Exposes typedefs such as `fpu_control_t`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _ALPHA_FPU_CONTROL_H`, `#if 0`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<features.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

The source is compiled into the alpha sysdeps portion of uClibc and is called by generic libc interfaces, compiler ABI entry points, or dynamic loader support code.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
