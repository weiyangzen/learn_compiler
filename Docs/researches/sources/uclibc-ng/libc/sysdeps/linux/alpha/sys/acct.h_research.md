# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/sys/acct.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/sys/acct.h` defines architecture accounting header forwarding for the uClibc-ng alpha Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<features.h>`, `<time.h>`.
- Defines macros/constants such as `_SYS_ACCT_H`, `__need_time_t`, `ACCT_COMM`, `AHZ`.
- Declares data records including `acct`.
- References external entry points `acct`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _SYS_ACCT_H`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<features.h>`, `<time.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates as an architecture-specific public `<sys/...>` header, feeding application builds, ptrace/core-dump tooling, signal context consumers, or compatibility shims that need kernel-visible layouts.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
- ABI checks should compare structure sizes, alignments, field offsets, and constant values against kernel headers or known target baselines.
