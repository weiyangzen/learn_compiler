# Research: sources/newlib-cygwin/winsup/cygwin/Makefile.am

## Purpose
`Makefile.am` defines the Automake build for `cygwin1.dll`, import libraries, sublibraries, generated sources, installation, and cleanup for the Cygwin runtime.

## Important APIs/Data Structures
Important variables include `DLL_NAME`, `NEW_DLL_NAME`, `DEF_FILE`, `LIB_NAME`, `TARGET_FILES`, `LIB_FILES`, `FHANDLER_FILES`, `LIBC_FILES`, `DLL_FILES`, `MM_FILES`, `SEC_FILES`, `SUBLIBS`, `LIBSERVER`, `BUILT_SOURCES`, and `VERSION_OFILES`. Important targets include `shared_info_magic.h`, `child_info_magic.h`, `globals.h`, `localtime.patched.c`, `tlsoffsets`, `uname_version.c`, `version.cc`, `$(NEW_DLL_NAME)`, `$(LIB_NAME)`, sublibrary rules, install/uninstall hooks, and tags.

## Control Flow
The file gathers source lists by subsystem, builds `libdll.a` from runtime sources and generated files, builds `libcygwin.a` import/static support pieces, generates metadata headers and version files, builds the cygserver support library from the sibling build directory, then links `new-cygwin1.dll` with `libdll.a`, version objects, `libcygserver.a`, and newlib libraries. The install step copies `new-cygwin1.dll` as `cygwin1.dll` and installs headers/libraries/LDIF data.

## Dependencies
It depends on `Makefile.am.common`, GNU make, Automake variables, target CPU conditionals, scripts such as `cygmagic`, `mkglobals_h`, `gentls_offsets`, `mkvers.sh`, `gendef`, `mkimport`, and `speclib`, plus newlib build outputs and the cygserver build directory.

## Integration Points
This is the main build integration point for `advapi32.cc`, `aarch64/fastcwd.cc`, fhandlers, cygheap/mm code, TLS offsets, generated syscall/export glue, Cygserver library linkage, and installed toolchain libraries.

## Risks
Source lists are manually maintained; missing a new file means it will not build into the DLL. Generated outputs depend on scripts and headers being in sync. The DLL link is custom rather than libtool-based, so linker flags and ordering are significant. Reproducible build settings depend on `SOURCE_DATE_EPOCH`.

## Test/Build Signals
Primary signals are successful `make all-local`, generation of built sources, linking `new-cygwin1.dll`, producing `libcygwin.a` and sublibraries, installing into the testsuite `testinst/bin`, and clean/uninstall targets removing generated artifacts.
