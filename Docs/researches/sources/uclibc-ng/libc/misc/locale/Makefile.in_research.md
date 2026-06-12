# Research: sources/uclibc-ng/libc/misc/locale/Makefile.in

## Purpose
`Makefile.in` builds the locale API from a multi-call `locale.c` source, with optional POSIX locale and xlocale entry points.

## Important APIs/Data Structures
- Baseline `CSRC-y includes setlocale.c`, `localeconv.c`, `_locale_init.c`, `and nl_langinfo.c`.
- `CSRC-$(UCLIBC_HAS_LOCALE)` adds `newlocale.c` and `__locale_mbrtowc_l.c`.
- `CSRC-$(UCLIBC_HAS_XLOCALE) adds nl_langinfo_l.c`, `duplocale.c`, `freelocale.c`, `uselocale.c`, `and __curlocale.c`.
- `MISC_LOCALE_*` variables map wrapper source files to object paths.
- `libc-y += $(MISC_LOCALE_OBJ)` contributes selected objects.

## Control Flow
Each small C wrapper defines one `L_*` selector and includes `locale.c`. This makefile chooses which wrappers are compiled according to locale feature symbols, so the same underlying implementation emits different public and hidden APIs.

## Dependencies
- Configuration symbols `UCLIBC_HAS_LOCALE` and `UCLIBC_HAS_XLOCALE`.
- The listed locale wrapper files and shared `locale.c`.
- Locale data structures referenced by `locale.c` when full locale support is enabled.

## Integration Points
- Connects global locale APIs, extended locale APIs, and internal multibyte conversion helpers to libc builds.
- Keeps C-only locale stubs buildable while allowing full locale and per-thread locale support when configured.

## Risks
- Wrapper source selection must match `#ifdef L_*` sections in `locale.c`; otherwise a public API can disappear silently.
- Full locale builds require generated locale data assumptions embedded in `locale.c`.
- Xlocale objects depend on hidden current-locale hooks and must not be selected without compatible support.

## Test/Build Signals
- C-only builds should still compile the baseline wrappers.
- Locale-enabled builds should include `newlocale.o` and `__locale_mbrtowc_l.o`.
- Xlocale builds should include `uselocale.o`, `duplocale.o`, `freelocale.o`, `nl_langinfo_l.o`, `and __curlocale.o`.
- Clean should remove locale `*.o` and `*.os` files.
