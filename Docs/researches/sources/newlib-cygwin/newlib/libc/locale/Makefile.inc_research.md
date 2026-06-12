# Research: sources/newlib-cygwin/newlib/libc/locale/Makefile.inc

## Purpose
registers the locale implementation sources and generated documentation outputs for the newlib libc build.

## Important APIs/Data Structures
The build fragment appends `setlocale.h`, `locale.c`, and `localeconv.c` unconditionally, then adds POSIX locale-object and category-loader sources when `!ELIX_LEVEL_1`. It also appends chew documentation outputs and the `locale.tex` chapter.

## Control Flow
Control flow is Automake-style conditional inclusion: the `!ELIX_LEVEL_1` branch controls whether `duplocale`, `freelocale`, `newlocale`, `nl_langinfo`, category loaders, and `uselocale` are compiled into `libc_a_SOURCES`.

## Dependencies
This fragment depends on the surrounding build system expanding `%D%`, `libc_a_SOURCES`, `LIBC_CHEWOUT_FILES`, `LIBC_CHAPTERS`, and the `ELIX_LEVEL_1` conditional.

## Integration Points
It is the local build integration point for all locale C files in this work item and determines whether the POSIX-2008 locale-object APIs are present in the archive.

## Risks
Ordering and conditional mistakes can leave implementation files out of the archive or documentation generation. Because locale files share internal symbols declared in `setlocale.h`, omitting one source can produce link failures rather than compile failures.

## Test/Build Signals
A successful libc archive build with and without `ELIX_LEVEL_1` is the main signal; documentation generation should also produce the listed `.def` files and `locale.tex` chapter entry.
