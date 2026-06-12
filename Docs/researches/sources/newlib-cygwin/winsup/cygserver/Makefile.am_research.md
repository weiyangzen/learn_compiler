# Research: sources/newlib-cygwin/winsup/cygserver/Makefile.am

## Purpose
This Automake file builds the Cygwin server support code both as a standalone `cygserver` program and as a noninstalled static library. It also installs cygserver documentation and default configuration.

## Important APIs/Data Structures
It includes `$(top_srcdir)/Makefile.am.common`, defines `cygserver_flags`, `AM_CXXFLAGS`, `noinst_LIBRARIES = libcygserver.a`, conditional `sbin_PROGRAMS = cygserver`, `bin_SCRIPTS = cygserver-config`, `cygserver_SOURCES`, `cygserver_CXXFLAGS`, `cygserver_LDADD`, `cygserver_LDFLAGS`, and `libcygserver_a_*` variables.

## Control Flow
Automake compiles the listed cygserver sources. When `BUILD_CYGSERVER` is true it links the `cygserver` executable with `-D__OUTSIDE_CYGWIN__`, static flags, and `-lntdll`; it always builds `libcygserver.a` from the same sources without `-D__OUTSIDE_CYGWIN__`. Install hooks copy `README` and `cygserver.conf` into documentation and defaults directories.

## Dependencies
The build depends on the shared winsup flags, Cygwin-specific headers, Windows/NTDLL linkage, and the source files listed in `cygserver_SOURCES`.

## Integration Points
The generated `cygserver/Makefile` is included from the top-level winsup recursive build when configured. The distinction between standalone and library preprocessor defines is important for files guarded by `__OUTSIDE_CYGWIN__`.

## Risks
Adding a source file requires updating both the executable and library source list through `cygserver_SOURCES`. `-Werror` makes warning changes build-breaking. The standalone executable uses linker flags that are specific to Cygwin server constraints.

## Test/Build Signals
Successful builds produce `libcygserver.a` and, when enabled, `cygserver`. Installation should place `cygserver.README` and the default `cygserver.conf` in their configured directories.
