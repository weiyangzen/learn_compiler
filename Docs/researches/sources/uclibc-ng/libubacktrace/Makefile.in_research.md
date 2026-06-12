# Research: sources/uclibc-ng/libubacktrace/Makefile.in

## Purpose
Defines source selection, compiler flags, object lists, library membership, and clean rules for uClibc's backtrace support library.

## Important APIs/Data Structures
- `CFLAGS-libubacktrace` adds `-DNOT_IN_libc`, `-DIS_IN_libubacktrace`, and stack protector flags.
- `libubacktrace_SRC-$(UCLIBC_HAS_BACKTRACE)` selects `backtracesyms.c` and `backtracesymsfd.c`.
- `libubacktrace_SRC_SHARED-$(UCLIBC_HAS_BACKTRACE)` selects generic `backtrace.c` unless replaced by arch sources.
- Includes optional `$(TARGET_ARCH)/Makefile.arch`; uses `libubacktrace-a-y` and `libubacktrace-so-y` to feed static/shared library builds.

## Control Flow
Make computes generic and arch-specific source lists, filters generic files when arch replacements exist, derives object paths, chooses PIC/non-PIC object suffixes based on `DOPIC`, and defines a combined `libubacktrace.oS` build rule.

## Dependencies
Depends on uClibc build variables (`TARGET_ARCH`, `UCLIBC_HAS_BACKTRACE`, `DOPIC`, `SSP_ALL_CFLAGS`), common compile macros (`compile-m`), and optional architecture make fragments.

## Integration Points
Integrated by the subdirectory `Makefile` and the top-level uClibc build. Architecture files such as `arm/Makefile.arch` override generic `backtrace.c`.

## Risks
Filtering by `notdir` means only basename collisions replace generic files; duplicate names in different arch subdirs must be intentional. `-fasynchronous-unwind-tables` is assigned specifically to `backtrace.c`, so arch replacements may need equivalent flags if unwinding depends on them.

## Test/Build Signals
Build matrix should include `UCLIBC_HAS_BACKTRACE=y/n`, `DOPIC=y/n`, and an architecture with a replacement implementation. Verify static archive and shared object both contain `backtrace`, `backtrace_symbols`, and `backtrace_symbols_fd` when enabled.
