# Research: sources/newlib-cygwin/winsup/utils/mingw/Makefile.am

## Purpose

`mingw/Makefile.am` defines the MinGW-built subset of Cygwin utilities. It exists separately because Automake cannot conveniently use different compilers for the same language inside one Makefile.

## Important APIs and Data Structures

The build file overrides `CXX` with `@MINGW_CXX@`, includes `Makefile.am.common`, and defines shared flags for MinGW C++ utilities. `bin_PROGRAMS` contains `cygcheck`, `cygwin-console-helper`, `ldh`, and `strace`; `noinst_PROGRAMS` contains `path-testsuite`.

Per-target variables define source files, include paths, linker flags, and libraries. Notable targets include `cygcheck_SOURCES` with `bloda.cc`, `dump_setup.cc`, and `path.cc`; `strace_SOURCES` with `path.cc`; and `path_testsuite_SOURCES` with `path.cc` plus `testsuite.cc`.

## Control Flow

Automake expands these declarations into compile, link, install, and test rules. Common compile flags disable exceptions, RTTI, and `__cxa_atexit`, set Windows target macros, and enable warnings-as-errors. Static linking is requested globally through `AM_LDFLAGS`.

## Dependencies

The file depends on configure substitution for `@MINGW_CXX@`, shared build logic in `$(top_srcdir)/Makefile.am.common`, Cygwin include directories, and Windows/import libraries such as `z`, `wininet`, `shlwapi`, `psapi`, and `ntdll`.

## Integration Points

This Makefile wires `bloda.cc` into `cygcheck`, builds `ldh` used by `ldd` for DLL dependency probing, and registers `path-testsuite` in `TESTS`. It also enforces MinGW-specific build settings independent of the Cygwin-compiled utility set.

## Risks

Changing shared flags can affect every MinGW utility. `-Werror` makes compiler-version warning changes build-breaking. The high-entropy VA linker flag is disabled for selected targets, so security and compatibility tradeoffs are encoded here. Include ordering uses `-idirafter`, making header precedence intentional and potentially fragile.

## Test and Build Signals

Build signals are successful MinGW compilation of all `bin_PROGRAMS` and `path-testsuite`. Test signals come from Automake running `path-testsuite` through `TESTS`, plus link success against the listed Windows libraries.
