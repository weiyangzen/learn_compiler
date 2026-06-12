# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/bits/elf-fdpic.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arm/bits/elf-fdpic.h` defines ARM FDPIC ELF load-map data structures for the uClibc-ng arm Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<elf.h>`.
- Defines macros/constants such as `_BITS_ELF_FDPIC_H`, `__RELOC_POINTER`.
- Declares data records including `elf32_fdpic_loadseg`, `elf32_fdpic_loadmap`, `elf32_fdpic_loadaddr`.
- Implements functions `__reloc_pointer`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _BITS_ELF_FDPIC_H`, `#if 0`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<elf.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `arm` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
- ABI checks should compare structure sizes, alignments, field offsets, and constant values against kernel headers or known target baselines.
