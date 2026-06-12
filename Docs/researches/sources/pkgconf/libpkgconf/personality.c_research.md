# Research: sources/pkgconf/libpkgconf/personality.c

## Purpose
`personality.c` manages cross-compilation personalities: default search/filter paths, sysroot, and default static/pure preferences.

## Important APIs/data structures
Exports are `pkgconf_cross_personality_default`, `pkgconf_cross_personality_find`, and `pkgconf_cross_personality_deinit`. `pkgconf_cross_personality_t` contains a name, path lists, sysroot, and boolean defaults. Static state tracks the shared default personality and a non-thread-safe init count.

## Control flow
The default personality is lazily initialized: it builds default search paths from platform-specific sources and system filter paths from configured macros, then increments a reference count. Deinit decrements/free-lists for the default or fully frees dynamically loaded personalities. In non-lite builds, `pkgconf_cross_personality_find` first treats the triplet as a direct path, validates triplet characters, searches XDG data locations, then `PERSONALITY_PATH`, and falls back to the default. Personality files are parsed with the generic parser and keyword dispatch table.

## Dependencies
It depends on path list functions, parser callbacks, output file formatting for warnings, configured macros such as `PKG_DEFAULT_PATH`, `SYSTEM_LIBDIR`, `SYSTEM_INCLUDEDIR`, and platform APIs for Windows or Haiku.

## Integration points
`client.c` consumes the selected personality for initial dir/filter/sysroot settings. Front-end code can select a triplet before constructing the client.

## Risks
The default personality is explicitly not thread-safe. `pkgconf_cross_personality_find` returns the default when a named personality is not found, which can hide missing configuration. Dynamic personality parsing does not validate required fields beyond what handlers populate.

## Test/build signals
Tests should cover default init/deinit reference counting, direct file loading, invalid triplet rejection, XDG/PERSONALITY_PATH lookup order, bool parsing, path-list parsing, fallback to default, and lite-build exclusion of file lookup.
