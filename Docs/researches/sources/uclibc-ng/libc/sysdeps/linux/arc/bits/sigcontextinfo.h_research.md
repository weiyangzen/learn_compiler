# Research: sources/uclibc-ng/libc/sysdeps/linux/arc/bits/sigcontextinfo.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arc/bits/sigcontextinfo.h` defines signal trampoline context access helpers for the uClibc-ng arc Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<features.h>`.
- Defines macros/constants such as `SIGCONTEXT`, `SIGCONTEXT_EXTRA_ARGS`, `GET_PC`, `GET_FRAME`, `GET_STACK`, `CALL_SIGHANDLER`.
- Declares data records including `sigcontext`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. The header provides a direct set of constants/types once the owning public header includes it.

## Dependencies

This file depends on preprocessor includes `<features.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.
- Signal-related definitions are tightly coupled to kernel signal frame layout and user-visible signal numbering.

## Test/Build Signals

- Cross-build uClibc for `arc` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
- ABI checks should compare structure sizes, alignments, field offsets, and constant values against kernel headers or known target baselines.
