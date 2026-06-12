# Research: sources/pkgconf/libpkgconf/path.h

## Purpose
`path.h` is a small companion header for path helpers that are implemented in `path.c` but used internally by modules needing basename manipulation.

## Important APIs/data structures
It declares `pkgconf_path_trim_basename(pkgconf_buffer_t *buf)` and `pkgconf_path_find_basename(const char *path)`, both exported with `PKGCONF_API`. It includes `libpkgconf.h` for `pkgconf_buffer_t` and visibility macros.

## Control flow
There is no runtime control flow. The header only exposes prototypes behind an include guard.

## Dependencies
It depends on `libpkgconf.h`, which in turn brings in public libpkgconf types and `PKGCONF_API`.

## Integration points
`pkg.c` includes this header to derive parent directories, package IDs, and install-prefix calculations. External consumers may also call these helpers because they are exported.

## Risks
This file expands the public surface for path mutation helpers. `pkgconf_path_trim_basename` mutates its buffer and callers must understand that contract. Because the header includes the broad umbrella header, it can increase compile coupling.

## Test/build signals
Header self-sufficiency can be checked by compiling a translation unit that includes only `libpkgconf/path.h`. Behavioral tests belong with `path.c`: basename extraction, in-place trimming, empty buffers, root paths, and Windows separator handling.
