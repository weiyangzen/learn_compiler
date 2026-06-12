# Research: sources/pkgconf/Makefile.lite

## Purpose
`Makefile.lite` builds a static, reduced-feature `pkgconf-lite` without the full libpkgconf shared-library install model, cross-compile support, or MSVC support. It also builds a lite test runner and runs a subset of tests.

## Important APIs/Data Structures
Variables group source files into `LIBPKGCONF_SRCS`, `CLI_CORE_SRCS`, `CLI_MAIN_SRCS`, `PKGCONF_SRCS`, and `TEST_RUNNER_SRCS`, then derive object lists. `CPPFLAGS` defines `PKGCONF_LITE`, include paths, and required path macros. Targets include `all`, `libpkgconf/config.h`, `pkgconf-lite`, `test-runner-lite`, `check`, `clean`, and preflight checks.

## Control Flow
`make -f Makefile.lite` runs `preflight`, generates a minimal `libpkgconf/config.h` by appending defines, compiles objects through built-in make rules, links `pkgconf-lite`, and strips it. `check` builds `test-runner-lite` and runs selected test categories. Preflight targets fail early if `SYSTEM_LIBDIR`, `SYSTEM_INCLUDEDIR`, or `PKG_DEFAULT_PATH` are unset.

## Dependencies
It depends on a C compiler, `strip`, make built-in C compilation rules, and caller-provided path variables. The CI lite job supplies Clang, sanitizer flags, and required path variables.

## Integration Points
The `lite` CI job in `test.yml` builds and checks this makefile. It reuses many normal libpkgconf and CLI sources but bypasses autotools, Meson, libtool, and install packaging.

## Risks
`libpkgconf/config.h` is generated with append redirection, so rerunning without `clean` can duplicate defines. The manually maintained source lists can drift from `Makefile.am` and Meson definitions. Sanitizer/static flags supplied by callers may interact poorly with unconditional `strip`.

## Test/Build Signals
Success is `make -f Makefile.lite ...` producing `pkgconf-lite` and `make -f Makefile.lite ... check` passing the listed basic, ordering, parser, personality, sbom, solver, sysroot, and tuple tests.
