# Research: sources/newlib-cygwin/winsup/configure.ac

## Purpose
This Autoconf input defines configuration for the Cygwin `winsup` subtree. It detects toolchain components, validates target support, sets build conditionals, and emits Makefiles for winsup subdirectories.

## Important APIs/Data Structures
Major macros include `AC_INIT`, `AC_CANONICAL_TARGET`, `AM_INIT_AUTOMAKE`, `AC_NO_EXECUTABLES`, compiler/tool checks, `AC_CYGWIN_INCLUDES`, `AM_CONDITIONAL`, `AC_CHECK_PROGS`, and `AC_CONFIG_FILES`. Shell variables include `winsup_srcdir`, `target_builddir`, `DLL_ENTRY`, `enable_doc`, `enable_cygserver`, `enable_utils`, `with_mingw_progs`, `build_dumper`, and `BFD_LIBS`.

## Control Flow
Configure initializes Automake, computes source/build directories, selects compilers and binutils, checks w32api header version, optionally defines `DEBUGGING`, rejects unsupported target CPUs except `x86_64` and `aarch64`, sets documentation/cygserver/utils conditionals, requires doc tools unless docs are disabled, checks optional MinGW compilers, configures dumper support, probes optional `libsframe` and `libzstd` dependencies for BFD, then writes Makefiles.

## Dependencies
It depends on Autoconf 2.59+, Automake, a GCC-like cross toolchain, MinGW headers with major version at least 13, and optional documentation and MinGW tools depending on selected options. It also depends on `acinclude.m4` for `AC_CYGWIN_INCLUDES`.

## Integration Points
This is the authoritative source for `winsup/configure`. It defines conditionals consumed by `winsup/Makefile.am` and subdirectory makefiles including cygserver, utils, testsuite, and docs.

## Risks
The configuration intentionally rejects unsupported CPUs, so new target ports must update this file. Documentation tools are fatal unless explicitly disabled. The BFD dependency list is guessed because libbfd lacks pkg-config metadata, so environment changes can affect dumper linkage.

## Test/Build Signals
Successful configure generates `Makefile`, `cygwin/Makefile`, `cygserver/Makefile`, `doc/Makefile`, `utils/Makefile`, `utils/mingw/Makefile`, `testsuite/Makefile`, and `testsuite/mingw/Makefile`. Failures report missing tools, unsupported targets, or insufficient w32api headers.
