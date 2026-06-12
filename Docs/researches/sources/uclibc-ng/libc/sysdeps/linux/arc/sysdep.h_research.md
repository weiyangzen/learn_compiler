# Research: sources/uclibc-ng/libc/sysdeps/linux/arc/sysdep.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arc/sysdep.h` defines sysdep implementation for the uClibc-ng arc Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<features.h>`, `<libc-internal.h>`, `<common/sysdep.h>`.
- Defines macros/constants such as `_LINUX_ARC_SYSDEP_H`, `ENTRY`, `END`.
- Assembly labels/entry points include `nm`, `name`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _LINUX_ARC_SYSDEP_H`, `#ifdef __ASSEMBLER__`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<features.h>`, `<libc-internal.h>`, `<common/sysdep.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

The source is compiled into the arc sysdeps portion of uClibc and is called by generic libc interfaces, compiler ABI entry points, or dynamic loader support code.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `arc` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
