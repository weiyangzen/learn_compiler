# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/divrem.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/divrem.h` defines divrem implementation for the uClibc-ng alpha Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<features.h>`, `<sys/regdef.h>`, `<asm/gentrap.h>`, `<asm/pal.h>`, `<machine/pal.h>`.
- Defines macros/constants such as `mask`, `divisor`, `compare`, `tmp1`, `tmp2`, `retaddr`, `arg1`, `arg2`, `result`, `DIV_ONLY`, `REM_ONLY`, `modulus`, `quotient`, `GETSIGN`, `STACK`, `LONGIFY`.
- Assembly labels/entry points include `__divqu`, `__remqu`, `UFUNC_NAME`, `$udiv`, `$done`, `$divbyzero`, `SFUNC_NAME`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifdef __linux__`, `#if IS_REM`, `#if SIZE == 8`, `#ifndef IS_IN_rtld`, `#if SIZE == 8`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<features.h>`, `<sys/regdef.h>`, `<asm/gentrap.h>`, `<asm/pal.h>`, `<machine/pal.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

The source is compiled into the alpha sysdeps portion of uClibc and is called by generic libc interfaces, compiler ABI entry points, or dynamic loader support code.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
