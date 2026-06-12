# Research: sources/valgrind/exp-bbv/tests/Makefile.am

## Purpose
This Automake file is the top-level test dispatcher for the `exp-bbv` tool. It selects architecture/platform-specific test subdirectories and distributes shared filter/data files.

## Important APIs/data structures
The main variables are `SUBDIRS`, `DIST_SUBDIRS`, `dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, `AM_CFLAGS`, and `AM_CXXFLAGS`. Shared scripts are `filter_bb` and `filter_stderr`; shared data includes `logo.include` and `logo.lzss_new`.

## Control flow
The file includes `Makefile.tool-tests.am`, initializes `SUBDIRS` to `.`, and conditionally appends `x86`, `x86-linux`, `amd64-linux`, `ppc32-linux`, or `arm-linux` based on configured Valgrind architecture/platform variables. It lists all possible subdirectories in `DIST_SUBDIRS` for distribution.

## Dependencies
It depends on configure-time variables such as `VGCONF_ARCHS_INCLUDE_X86`, `VGCONF_PLATFORMS_INCLUDE_AMD64_LINUX`, and `VGCONF_PLATFORMS_INCLUDE_ARM_LINUX`. It also depends on shared test build rules from `Makefile.tool-tests.am`.

## Integration points
This file controls which exp-bbv platform test directories participate in `make check`. The shared logo assets are used by low-level assembly tests such as `ll.S` in platform directories.

## Risks
Platform-condition logic must match the actual directories and available tool binaries. Missing shared scripts or logo assets can break tests in child directories that include or delegate to them. The top-level `check_PROGRAMS` is empty, so all executable test coverage is delegated to subdirectories.

## Test/build signals
During configuration and `make check`, the selected `SUBDIRS` list indicates which platform tests will build. A successful distribution build includes all `DIST_SUBDIRS` and `EXTRA_DIST` assets even when not active on the host.
