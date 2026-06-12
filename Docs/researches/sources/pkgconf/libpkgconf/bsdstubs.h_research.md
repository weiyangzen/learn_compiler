# Research: sources/pkgconf/libpkgconf/bsdstubs.h

## Purpose
`bsdstubs.h` declares pkgconf-prefixed compatibility wrappers for BSD-style libc and OpenBSD security functions.

## Important APIs and Data Structures
The header declares `pkgconf_strlcpy()`, `pkgconf_strlcat()`, `pkgconf_strndup()`, `pkgconf_reallocarray()`, `pkgconf_pledge()`, and `pkgconf_unveil()`, all with `PKGCONF_API` visibility. It uses C++ linkage guards.

## Control Flow
The header itself has no runtime flow. It lets callers target pkgconf wrapper names while `bsdstubs.c` decides whether to use platform functions or fallback implementations.

## Dependencies
It includes `libpkgconf/libpkgconf-api.h` for export annotations and assumes standard type declarations such as `size_t` are available through including context or project headers.

## Integration Points
The wrappers are used by CLI sandboxing code and allocation/string utilities. Generated feature checks in `configure.ac` and Meson configuration determine the implementation behavior.

## Risks
The header declares `pkgconf_strlcpy()` and `pkgconf_strlcat()`, but their implementations are outside this listed file subset. Link targets must include the relevant source providing them. Callers may overestimate security behavior on platforms where pledge/unveil are no-ops.

## Test and Build Signals
Full library link tests should verify all declared symbols are provided. Platform matrix builds should validate fallback and native paths.
