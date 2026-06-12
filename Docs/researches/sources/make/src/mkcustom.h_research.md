# Research: sources/make/src/mkcustom.h

## Purpose

`mkcustom.h` is a customization tail included at the end of generated `config.h`. Because it is included everywhere, including imported gnulib content, it sets global compilation expectations before normal project headers and system headers are processed. Its main role is to normalize `HAVE_CONFIG_H`, request GNU extensions, configure `alloca`, and declare fallback prototypes for functions implemented in `misc.c`.

## Important APIs/Data Structures

- Defines `HAVE_CONFIG_H` after undefining any previous value.
- Defines `_GNU_SOURCE` before system headers to expose GNU/libc extension APIs.
- Handles `alloca` availability through `<alloca.h>`, AIX `#pragma alloca`, or a manual declaration on non-GCC non-Windows builds.
- Includes `<stddef.h>` for `size_t`.
- Declares fallback prototypes for `strcasecmp()`, `strncasecmp()`, `mempcpy()`, and `stpcpy()` when configure did not find native or equivalent implementations.

## Control Flow

This file has no runtime control flow. Its compile-time flow is controlled by configure feature macros such as `HAVE_ALLOCA_H`, `_AIX`, `HAVE_STRCASECMP`, `HAVE_STRICMP`, `HAVE_STRCMPI`, `HAVE_STRNCASECMP`, `HAVE_STRNICMP`, `HAVE_STRNCMPI`, `HAVE_MEMPCPY`, and `HAVE_STPCPY`. The declarations here align with fallback implementations in `misc.c`.

## Dependencies

`mkcustom.h` depends on the generated `config.h` context that includes it and the configure macros available there. It depends on `misc.c` to supply declared replacement functions when native libc equivalents are missing. It deliberately avoids project-local dependencies because it is included very early and broadly.

## Integration Points

- `makeint.h` includes `<config.h>`, which includes this file at the end.
- `misc.c` implements the fallback functions declared here.
- Any source file that uses case-insensitive comparisons, `mempcpy()`, or `stpcpy()` can rely on prototypes being available consistently after `config.h`.
- Gnulib-imported files see this customization as well, so macro choices here can influence third-party compatibility code.

## Risks

- Since it is included before almost everything, adding project headers or heavy declarations here could create circular or platform-specific breakage.
- `_GNU_SOURCE` changes system-header feature exposure globally; moving or removing it can alter prototypes and behavior.
- Incorrect configure macros can either hide needed fallback prototypes or conflict with native declarations.
- Manual `alloca()` declaration paths are sensitive to compiler/platform conventions.

## Test/Build Signals

- Configure/build tests on systems with and without native `strcasecmp`, `strncasecmp`, `mempcpy`, `stpcpy`, and `alloca` validate this file.
- Warning-free builds are important because this header controls early prototypes used across all translation units.
- Gnulib-related builds should be checked after any change because this file explicitly affects imported code too.
