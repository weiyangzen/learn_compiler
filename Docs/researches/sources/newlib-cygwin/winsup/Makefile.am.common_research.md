# Research: sources/newlib-cygwin/winsup/Makefile.am.common

## Purpose
This shared Automake include centralizes common compiler flags for the `winsup` subtree. It keeps C and C++ flag definitions consistent across subdirectory makefiles.

## Important APIs/Data Structures
`flags_common` defines warning and code-generation flags: `-Wall`, `-Wstrict-aliasing`, `-Wwrite-strings`, `-fno-common`, `-pipe`, `-fbuiltin`, and `-fmessage-length=0`. `cxxflags_common` adds `$(AM_CPPFLAGS)`, disables RTTI, exceptions, and `__cxa_atexit`, and appends common flags. `cflags_common` combines `$(AM_CPPFLAGS)` with common flags.

## Control Flow
There is no runtime flow. Subdirectory `Makefile.am` files include this file and consume the shared variables in their `*_CFLAGS` or `*_CXXFLAGS`.

## Dependencies
The definitions assume GCC-compatible options and an `AM_CPPFLAGS` value provided by configure macros. C++ consumers must tolerate disabled RTTI and exceptions.

## Integration Points
`winsup/cygserver/Makefile.am` includes this file and derives `cygserver_flags` from `cxxflags_common`. Other winsup subdirectories can use the same shared variables.

## Risks
Changing this file has broad build impact. Flags like `-fno-exceptions` and `-fno-rtti` are architectural assumptions for Cygwin support code, not local cygserver preferences.

## Test/Build Signals
Successful Automake output and compilation of subdirectories using these variables indicate the shared flags are compatible with the configured compiler.
