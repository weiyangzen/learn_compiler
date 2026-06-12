# Research: sources/pkgconf/meson.build

## Purpose
Defines the Meson build, install, and test topology for pkgconf 2.5.1. It configures compiler feature macros, platform warnings, libpkgconf, the pkgconf/bomtool/spdxtool executables, test binaries, installed metadata, and Windows MSI packaging support.

## Important APIs/Data Structures
Key Meson objects are `cc`, `fuzzing`, `cdata`, `libpkgconf`, `dep_libpkgconf`, `pkgconf_exe`, `bomtool_exe`, `spdxtool_exe`, `test_runner_exe`, and `test_path_utils_exe`. Configuration keys include `HAVE_*`, `PKG_DEFAULT_PATH`, `PERSONALITY_PATH`, `SYSTEM_LIBDIR`, `SYSTEM_INCLUDEDIR`, `PACKAGE_*`, `abs_top_srcdir`, and `abs_top_builddir`.

## Control Flow
The file initializes project defaults, chooses GCC/Clang-style or MSVC-style arguments, validates the fuzzing option, probes libc functions, computes default pkg-config and personality paths, enters `libpkgconf`, builds the shared/static library and CLIs, registers path and fixture-driven suites, installs man/doc/aclocal files, and conditionally prepares a WiX MSI on Windows.

## Dependencies
Depends on Meson >=0.56, a C99 compiler, Meson's `pkgconfig` module, pkgconf source directories, Python 3 for license RTF conversion, optional WiX >=5.0 on Windows, and optional fuzzer subdir support when clang/unix fuzzing is enabled.

## Integration Points
It is the main integration point between libpkgconf sources, CLI frontends, SBOM tooling, test fixtures, pkg-config metadata generation, installation layout, and Windows packaging.

## Risks
Path computation is prefix/libdir/datadir sensitive; static builds change exported compile flags; Windows packaging depends on CPU-family mapping and external WiX availability; fuzzing silently degrades to disabled on unsupported platforms; test coverage depends on the listed fixture suites staying in sync with `tests/test-runner.c`.

## Test/Build Signals
`meson setup`, `meson compile`, and `meson test` exercise this file. Named Meson tests include `path-utils` plus `basic`, `ordering`, `parser`, `personality`, `solver`, `sbom`, `sysroot`, `tuple`, `spdxtool`, and `symlink`; `meson install` validates installed man pages, docs, `pkg.m4`, and generated `libpkgconf.pc`.
