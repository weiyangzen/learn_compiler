# Research: sources/uclibc-ng/libc/string/Makefile.in

## Purpose

`sources/uclibc-ng/libc/string/Makefile.in` selects generic, locale, wchar, xlocale, and architecture-specific string objects for uClibc.

## Important APIs and Data Structures

Important variables include `STRING_ARCH_DIR`, `STRING_ARCH_OBJS`, `STRING_GENERIC_SRC`, `STRING_CSRC`, `STRING_WSRC`, `STRING_XLSRC`, `STRING_WXSRC`, `libc-y`, `libc-nomulti-*`, `and CLEAN_libc/string`.

## Control Flow

The make logic discovers arch and subarch sources, filters generic sources that are replaced by optimized objects, conditionally adds wchar/xlocale/locale sources, and appends the final object list to libc build variables.

## Dependencies

It depends on configuration variables such as `TARGET_ARCH`, `TARGET_SUBARCH`, `UCLIBC_HAS_STRING_ARCH_OPT`, `UCLIBC_HAS_STRING_GENERIC_OPT`, `UCLIBC_HAS_LOCALE`, `UCLIBC_HAS_WCHAR`, `and UCLIBC_HAS_XLOCALE`.

## Integration Points

It is the central integration point for top-level string sources, generic fallbacks, and arch assembly overrides.

## Risks

Risks include duplicate symbol selection, missing locale/wchar objects under configuration changes, and wildcard/filter mistakes that silently choose generic code over optimized code.

## Test and Build Signals

Signals are build logs showing expected object selection for generic and arch builds, plus `make clean` removing generated string objects.
