# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/sys/io.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/sys/io.h` defines I/O port API stubs for this architecture for the uClibc-ng alpha Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<features.h>`.
- Defines macros/constants such as `_SYS_IO_H`.
- Declares enumerations including `__pciconfig_iobase_which`.
- References external entry points `ioperm`, `iopl`, `_bus_base`, `bus_base`, `_bus_base_sparse`, `bus_base_sparse`, `_hae_shift`, `hae_shift`, `pciconfig_iobase`, `pciconfig_read`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _SYS_IO_H`, `#if defined __UCLIBC_LINUX_SPECIFIC__`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<features.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates as an architecture-specific public `<sys/...>` header, feeding application builds, ptrace/core-dump tooling, signal context consumers, or compatibility shims that need kernel-visible layouts.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
