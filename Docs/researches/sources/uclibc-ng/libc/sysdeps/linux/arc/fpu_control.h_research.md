# Research: sources/uclibc-ng/libc/sysdeps/linux/arc/fpu_control.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arc/fpu_control.h` defines FPU control-word defaults and accessor macros for the uClibc-ng arc Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<features.h>`.
- Defines macros/constants such as `_FPU_CONTROL_H`, `_FPU_RESERVED`, `_FPU_DEFAULT`, `_FPU_GETCW`, `_FPU_SETCW`, `_FPU_GETS`, `_FPU_SETS`, `_FPU_FPSR_DEFAULT`, `__FPU_RND_SHIFT`, `__FPU_RND_MASK`.
- Exposes typedefs such as `fpu_control_t`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _FPU_CONTROL_H`, `#if !defined(__ARC_FPU_SP__) && !defined(__ARC_FPU_DP__)`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<features.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

The source is compiled into the arc sysdeps portion of uClibc and is called by generic libc interfaces, compiler ABI entry points, or dynamic loader support code.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `arc` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
