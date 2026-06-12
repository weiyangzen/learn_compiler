# Research: sources/uclibc-ng/libc/sysdeps/linux/Makefile.in

## Purpose
defines build-system wiring for the uClibc-ng sysdeps subtree, selecting architecture-specific objects, headers, and generated dependency inputs.

## Important APIs/Data Structures
- Make variables or rule targets detected in this file: `subdirs`.
- Direct include/build inputs visible in the file: `$(top_srcdir)libc/sysdeps/linux/Makefile.commonarch`, `$(top_srcdir)libc/sysdeps/linux/common/Makefile.in`, `$(top_srcdir)libc/sysdeps/linux/$(TARGET_ARCH)/Makefile.arch`.

## Control Flow
- is a glue unit whose control flow is determined by build inclusion, exported labels, or declarations rather than complex local branching
- Make evaluation is declarative: variables are extended, conditional fragments select architecture-specific inputs, and included fragments pass those choices upward to the recursive build.

## Dependencies
- Direct includes or make includes: `$(top_srcdir)libc/sysdeps/linux/Makefile.commonarch`, `$(top_srcdir)libc/sysdeps/linux/common/Makefile.in`, `$(top_srcdir)libc/sysdeps/linux/$(TARGET_ARCH)/Makefile.arch`.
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

