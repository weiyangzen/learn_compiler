# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/jmpbuf-offsets.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/jmpbuf-offsets.h` defines register slot offsets inside architecture jmp_buf for the uClibc-ng alpha Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Defines macros/constants such as `JB_S0`, `JB_S1`, `JB_S2`, `JB_S3`, `JB_S4`, `JB_S5`, `JB_PC`, `JB_FP`, `JB_SP`, `JB_F2`, `JB_F3`, `JB_F4`, `JB_F5`, `JB_F6`, `JB_F7`, `JB_F8`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. The header provides a direct set of constants/types once the owning public header includes it.

## Dependencies

This file depends on the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

The source is compiled into the alpha sysdeps portion of uClibc and is called by generic libc interfaces, compiler ABI entry points, or dynamic loader support code.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.
- Any jmp-buffer slot change must stay synchronized with the hand-written setjmp/longjmp assembly.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
