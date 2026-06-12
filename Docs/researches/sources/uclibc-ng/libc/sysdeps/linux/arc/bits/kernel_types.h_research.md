# Research: sources/uclibc-ng/libc/sysdeps/linux/arc/bits/kernel_types.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arc/bits/kernel_types.h` defines kernel ABI typedef mapping for the uClibc-ng arc Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Defines macros/constants such as `__ASM_GENERIC_POSIX_TYPES_H`.
- Exposes typedefs such as `__kernel_dev_t`, `__kernel_ino_t`, `__kernel_mode_t`, `__kernel_nlink_t`, `__kernel_off_t`, `__kernel_pid_t`, `__kernel_ipc_pid_t`, `__kernel_uid_t`, `__kernel_gid_t`, `__kernel_size_t`, `__kernel_ssize_t`, `__kernel_ptrdiff_t`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef __ASM_GENERIC_POSIX_TYPES_H`, `#ifdef __USE_ALL`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `arc` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
- ABI checks should compare structure sizes, alignments, field offsets, and constant values against kernel headers or known target baselines.
