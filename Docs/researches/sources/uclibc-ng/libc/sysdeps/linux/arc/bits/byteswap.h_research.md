# Research: sources/uclibc-ng/libc/sysdeps/linux/arc/bits/byteswap.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arc/bits/byteswap.h` defines byte-swap helpers for the uClibc-ng arc Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<bits/byteswap-common.h>`.
- Defines macros/constants such as `_ASM_BITS_BYTESWAP_H`, `__bswap_non_constant_32`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _ASM_BITS_BYTESWAP_H`, `#ifdef __Xswape /* gcc defined if -mswape is enabled */`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<bits/byteswap-common.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `arc` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
