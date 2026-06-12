# Research: sources/pkgconf/libpkgconf/meson.build

## Purpose
This Meson fragment configures generated libpkgconf configuration output and installs public headers for consumers of the Meson build.

## Important APIs/data structures
The file uses Meson functions `configure_file` and `install_headers`. It consumes `config.h.meson`, writes `config.h` from `cdata`, and installs `libpkgconf.h`, `stdinc.h`, `iter.h`, `bsdstubs.h`, and `libpkgconf-api.h` under `pkgconf/libpkgconf`.

## Control flow
During Meson configuration, `configure_file` materializes `config.h`. During install, `install_headers` arranges the listed headers in the requested subdirectory. There is no compile-time source list in this file.

## Dependencies
It depends on a parent Meson file defining `cdata` and adding the actual library targets. It also depends on `config.h.meson` existing in the same directory.

## Integration points
Implementation files include `<libpkgconf/config.h>`, so the generated header is part of every Meson build. Installed headers are the external API surface used by downstream applications.

## Risks
If new public headers are added but not listed here, Meson installs an incomplete development package. Conversely, installing internal-only headers expands the supported API surface. Missing `cdata` definitions or mismatched config keys can produce broken feature detection.

## Test/build signals
Useful signals are a clean Meson configure/build/install, compile of a downstream program against the install tree, and comparison with autotools-installed headers to catch packaging drift.
