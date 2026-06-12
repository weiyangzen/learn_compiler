# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/bits/sigcontextinfo.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arm/bits/sigcontextinfo.h` defines signal trampoline context access helpers for the uClibc-ng arm Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<bits/armsigctx.h>`, `<linux/version.h>`.
- Defines macros/constants such as `SIGCONTEXT`, `SIGCONTEXT_EXTRA_ARGS`, `GET_PC`, `GET_FRAME`, `GET_STACK`, `ADVANCE_STACK_FRAME`, `CALL_SIGHANDLER`.
- Declares data records including `k_sigcontext`, `layout`.
- Assembly labels/entry points include `ctx.v20.reg.ARM_pc`, `ctx.v20.reg.ARM_fp`, `ctx.v20.reg.ARM_sp`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#if LINUX_VERSION_CODE > 131328`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<bits/armsigctx.h>`, `<linux/version.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.
- Signal-related definitions are tightly coupled to kernel signal frame layout and user-visible signal numbering.

## Test/Build Signals

- Cross-build uClibc for `arm` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
- ABI checks should compare structure sizes, alignments, field offsets, and constant values against kernel headers or known target baselines.
