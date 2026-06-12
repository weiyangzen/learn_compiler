# Research: sources/uclibc-ng/libc/stdlib/Makefile.in

## Purpose

`sources/uclibc-ng/libc/stdlib/Makefile.in` is the main stdlib make fragment that selects stdlib sources according to uClibc configuration flags.

## Important APIs/Data Structures

Important build variables include `CSRC-y`, `CSRC-$(...)`, `STDLIB_DIR`, `STDLIB_OUT`, `STDLIB_SRC`, `STDLIB_OBJ`, `libc-y`, `libc-static-y`, `libc-shared-y`, `libc-nonshared-y`, `and objclean-y`.

## Control Flow

The fragment declares `CSRC-*` source lists, appends feature-gated files for floats, wchar, PTY, xlocale, and malloc support, maps sources to object paths, and contributes objects to static, shared, nonshared, and nomulti libc variables.

## Dependencies

Depends on the top-level uClibc make system, configuration variables such as `UCLIBC_HAS_FLOATS`, `UCLIBC_HAS_WCHAR`, `UCLIBC_HAS_XLOCALE`, `UCLIBC_HAS_PTY`, and included allocator fragments.

## Integration Points

Integrates stdlib and allocator sources into the libc archive/shared-library build and controls which ABI entry points exist for a given configuration.

## Risks

Risks include accidentally omitting a feature-gated object, creating duplicate symbols between multi-source fragments, or failing to clean generated objects after configuration changes.

## Test/Build Signals

Build signals are make dependency expansion, successful libc object compilation for representative configurations, and clean-target removal of stdlib object suffixes.
