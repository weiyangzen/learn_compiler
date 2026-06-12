# Research: sources/uclibc-ng/libc/misc/locale/__curlocale.c

## Purpose
`__curlocale.c` is a selector wrapper for the shared locale implementation. It defines `L___curlocale` and includes `locale.c` so this compilation unit emits the current-locale weak hooks code.

## Important APIs/Data Structures
- `#define L___curlocale` selects one `#ifdef` section inside `locale.c`.
- `#include "locale.c"` supplies all actual implementation code.
- The emitted API surface is `__curlocale()` and `__curlocale_set()` weak thread/current-locale accessors.
- Feature symbols such as `__UCLIBC_HAS_LOCALE__`, `__UCLIBC_HAS_XLOCALE__`, `__UCLIBC_HAS_THREADS__`, and wchar/ctype locale options further shape the compiled section.

## Control Flow
The wrapper itself has no runtime control flow. During compilation, the preprocessor selects the matching `L_*` block from `locale.c`; at runtime, control flow is the one described in the shared implementation section for that API.

## Dependencies
- The listed `locale.c` multi-call implementation.
- Locale headers and internal locale data structures included by `locale.c`.
- The locale make rules that decide whether this wrapper is compiled.
- Configuration symbols that enable full locale or xlocale support.

## Integration Points
- Keeps each locale API in a separate object while sharing one implementation file.
- Allows the build system to include only the wrappers supported by the current uClibc configuration.
- Ensures hidden/public symbol definitions come from the common `locale.c` code path.

## Risks
- The selector macro must exactly match a section name in `locale.c` or the object may compile without the intended symbol.
- Behavior cannot be understood from this wrapper alone; changes in `locale.c` affect this object directly.
- Feature-gate mismatches between `Makefile.in` and `locale.c` can create missing or duplicate locale APIs.

## Test/Build Signals
- Compilation of this file should produce an object containing `__curlocale()` and `__curlocale_set()` weak thread/current-locale accessors.
- C-only, full-locale, xlocale, threaded, and wchar configurations should be tested when the selected section references them.
- Symbol tests should verify no unrelated `L_*` sections are emitted by this wrapper.
