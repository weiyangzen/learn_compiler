# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/jmpbuf-unwind.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/jmpbuf-unwind.h` defines unwinding tests for frames saved by jmp_buf for the uClibc-ng alpha Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<setjmp.h>`, `<jmpbuf-offsets.h>`, `<stdint.h>`, `<unwind.h>`.
- Defines macros/constants such as `_JMPBUF_UNWINDS`, `_JMPBUF_CFA_UNWINDS_ADJ`, `_JMPBUF_UNWINDS_ADJ`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifdef __UCLIBC_HAS_THREADS_NATIVE__`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<setjmp.h>`, `<jmpbuf-offsets.h>`, `<stdint.h>`, `<unwind.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

The source is compiled into the alpha sysdeps portion of uClibc and is called by generic libc interfaces, compiler ABI entry points, or dynamic loader support code.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.
- Any jmp-buffer slot change must stay synchronized with the hand-written setjmp/longjmp assembly.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
