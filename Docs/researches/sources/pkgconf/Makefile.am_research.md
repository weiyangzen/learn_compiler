# Research: sources/pkgconf/Makefile.am

## Purpose
`Makefile.am` defines pkgconf’s Automake build, install, distribution, and test rules. It builds the shared `libpkgconf` library, CLI tools, test programs, man pages, pkg-config metadata, m4 macro installation, and the test-suite check target.

## Important APIs/Data Structures
Key Automake variables include `bin_PROGRAMS`, `lib_LTLIBRARIES`, `EXTRA_DIST`, `nobase_pkginclude_HEADERS`, `libpkgconf_la_SOURCES`, `dist_man_MANS`, `pkgconf_SOURCES`, `bomtool_SOURCES`, `spdxtool_SOURCES`, `noinst_PROGRAMS`, and `dist_doc_DATA`. `AM_CFLAGS` injects configured paths such as `PERSONALITY_PATH`, `PKG_DEFAULT_PATH`, `SYSTEM_INCLUDEDIR`, and `SYSTEM_LIBDIR`.

## Control Flow
Autotools expands this file into a Makefile. Normal builds compile `libpkgconf.la`, `pkgconf`, `bomtool`, and `spdxtool`. The custom `check` target first runs `test-path-utils`, then runs `test-runner` against each test category under `t/` with fixtures from `tests/` and the build directory as tool path.

## Dependencies
The file depends on Autoconf/Automake/Libtool substitution variables and the source tree layout for CLI, library, docs, tests, fixtures, man pages, and m4 files. It expects `test-runner` to understand `--test-fixtures` and `--tool-dir`.

## Integration Points
This is exercised by `autogen.sh`, the release workflow’s `make distcheck`, and the CI workflow’s Debian/Alpine autotools jobs. Its `EXTRA_DIST` list determines which tests, fixtures, docs, Meson files, and packaging inputs land in release tarballs.

## Risks
The large `EXTRA_DIST` list can drift when tests or fixtures are added or renamed, causing `distcheck` failures or incomplete tarballs. `check` manually enumerates test categories, so new categories need explicit inclusion. Installed headers and library version-info must stay aligned with API changes.

## Test/Build Signals
Important signals are successful `./configure && make`, `make check`, and `make distcheck`. CI jobs in `test.yml` and release tarball generation both rely on those signals.
