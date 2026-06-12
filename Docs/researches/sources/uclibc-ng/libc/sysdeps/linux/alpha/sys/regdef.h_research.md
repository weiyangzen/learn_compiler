# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/sys/regdef.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/sys/regdef.h` defines assembler register-name aliases for the uClibc-ng alpha Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Defines macros/constants such as `__alpha_regdef_h__`, `v0`, `t0`, `t1`, `t2`, `t3`, `t4`, `t5`, `t6`, `t7`, `s0`, `s1`, `s2`, `s3`, `s4`, `s5`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef __alpha_regdef_h__`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates as an architecture-specific public `<sys/...>` header, feeding application builds, ptrace/core-dump tooling, signal context consumers, or compatibility shims that need kernel-visible layouts.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
