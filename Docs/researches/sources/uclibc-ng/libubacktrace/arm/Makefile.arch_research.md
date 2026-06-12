# Research: sources/uclibc-ng/libubacktrace/arm/Makefile.arch

## Purpose
Adds the ARM-specific backtrace implementation to libubacktrace builds.

## Important APIs/Data Structures
- `libubacktrace_ARCH_SRC-$(UCLIBC_HAS_BACKTRACE) := backtrace.c` selects `arm/backtrace.c`.
- `libubacktrace_ARCH_SRCS` and `libubacktrace_ARCH_OBJS` derive full source/object paths.
- Appends PIC or non-PIC arch objects to `libubacktrace-a-y` and shared `.oS` objects to `libubacktrace-so-y`.

## Control Flow
When included by `libubacktrace/Makefile.in`, this fragment declares arch objects before generic source filtering removes the generic `backtrace.c`.

## Dependencies
Depends on `libubacktrace_ARCH_DIR`, `libubacktrace_ARCH_OUT`, `DOPIC`, and `UCLIBC_HAS_BACKTRACE` from the parent makefile.

## Integration Points
Overrides the generic unwinder on ARM, because the parent makefile filters out sources with matching basenames when `libubacktrace_ARCH_SRC-y` is non-empty.

## Risks
If `TARGET_ARCH` does not match the directory naming convention, this fragment will not load. Any ARM unwind-specific compiler flags must be handled in parent or common rules.

## Test/Build Signals
An ARM build with `UCLIBC_HAS_BACKTRACE=y` should compile `libubacktrace/arm/backtrace.c` and not the generic `libubacktrace/backtrace.c`.
