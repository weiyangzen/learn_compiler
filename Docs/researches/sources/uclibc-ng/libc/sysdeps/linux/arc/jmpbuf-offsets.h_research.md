# Research: sources/uclibc-ng/libc/sysdeps/linux/arc/jmpbuf-offsets.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arc/jmpbuf-offsets.h` defines register slot offsets inside architecture jmp_buf for the uClibc-ng arc Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Defines macros/constants such as `__JMP_BUF_SP`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. The header provides a direct set of constants/types once the owning public header includes it.

## Dependencies

This file depends on the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

The source is compiled into the arc sysdeps portion of uClibc and is called by generic libc interfaces, compiler ABI entry points, or dynamic loader support code.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.
- Any jmp-buffer slot change must stay synchronized with the hand-written setjmp/longjmp assembly.

## Test/Build Signals

- Cross-build uClibc for `arc` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
