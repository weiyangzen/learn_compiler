# Research: sources/pkgconf/libpkgconf/stdinc.h

## Purpose
`stdinc.h` centralizes standard-library includes and platform compatibility macros used by libpkgconf implementation files.

## Important APIs/data structures
It defines `PATH_DEV_NULL`, `SIZE_FMT_SPECIFIER`, `PKGCONF_ITEM_SIZE`, `PKG_CONFIG_PATH_SEP_S`, and `PKG_DIR_SEP_S`. On Windows it also maps `strcasecmp`, `strncasecmp`, and `realpath`, defines `ssize_t` when needed, includes `win-dirent.h` for non-MinGW MSVC builds, and sets `WIN32_LEAN_AND_MEAN`.

## Control flow
Compile-time branches select Windows, Haiku, or POSIX-like includes and macro values. There is no runtime logic.

## Dependencies
The file includes common C headers, system headers, Windows headers on `_WIN32`, Haiku `FindDirectory.h` on `__HAIKU__`, and POSIX directory/stat/unistd headers otherwise.

## Integration points
Most `.c` files include `stdinc.h` before `libpkgconf.h`. Its path separator and item-size macros are used by file I/O, path splitting, parser warnings, output formatting, package lookup buffers, and trace formatting.

## Risks
Platform macro mistakes can break path parsing, format specifiers, or directory scanning. `PKGCONF_ITEM_SIZE` is based on platform path limits plus 1024, so fixed stack buffers still exist in callers. Including broad platform headers may cause macro conflicts.

## Test/build signals
Build signals are successful compilation on POSIX, Windows MSVC, MinGW, and Haiku where available. Runtime tests should include path separator behavior, size formatting in diagnostics, and directory scanning through the selected dirent implementation.
