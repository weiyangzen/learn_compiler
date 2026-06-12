# Research: sources/uclibc-ng/libc/sysdeps/linux/Makefile.commonarch

## Purpose
defines build-system wiring for the uClibc-ng sysdeps subtree, selecting architecture-specific objects, headers, and generated dependency inputs.

## Important APIs/Data Structures
- Make variables or rule targets detected in this file: `ARCH_DIR`, `ARCH_OUT`, `ARCH_CSRC`, `ARCH_COBJ`, `ARCH_SSRC`, `ARCH_SOBJ`, `ARCH_OBJS-y`, `libc-y`, `libc-nomulti-y`, `objclean-y`, `CFLAGS-OMIT-crt1.S`, `CFLAGS-OMIT-crti.S`, `CFLAGS-OMIT-crtn.S`, `CFLAGS-OMIT-crtreloc.c`, `CFLAGS-crti.S`, `CFLAGS-crtn.S`, `ARCH_HEADERS_OUT`, `headers-y`.

## Control Flow
- is a glue unit whose control flow is determined by build inclusion, exported labels, or declarations rather than complex local branching
- Make evaluation is declarative: variables are extended, conditional fragments select architecture-specific inputs, and included fragments pass those choices upward to the recursive build.

## Dependencies
- Build dependencies are expressed through uClibc-ng make variables and included make fragments rather than C includes.

## Integration Points
- Feeds the Linux `linux` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.
- Included by the recursive uClibc-ng build so object lists, header installs, and per-architecture flags are visible to higher-level make rules.

## Risks
- Object-list or include-order mistakes can silently select the wrong generic versus architecture-specific implementation.
- Generated dependency paths and install-header lists must remain relative to the expected build-tree variables.

## Test/Build Signals
- Build signal: run the configured uClibc-ng make path for the affected architecture and inspect whether the intended objects and generated headers are selected.
- Test signal: use a clean rebuild after touching this file because stale object lists can hide dependency mistakes.

