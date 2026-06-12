# Research: sources/yasm/Mkfiles/vc15/config.h

## Purpose
This pre-generated configuration header lets the Visual Studio 2017/VC15 project files build Yasm without running Autoconf or CMake.

## Important APIs/Data Structures
It includes `YASM-VERSION.h`, maps path helpers to Windows-specific implementations, sets `CPP_PROG` to `cpp`, defines package identity macros, and records availability macros for Windows/MSVC features such as `HAVE_DIRECT_H`, `HAVE__STRICMP`, `HAVE_TOASCII`, and `toascii __toascii`.

## Control Flow
The compiler includes this header through `HAVE_CONFIG_H`; preprocessor conditionals throughout Yasm use the defined or undefined feature macros to select platform code.

## Dependencies
Depends on the matching Visual Studio 2017/VC15 build files, `YASM-VERSION.h`, and source files that consume Autoconf-style `HAVE_*` macros.

## Integration Points
Integrates the non-configure Visual Studio 2017/VC15 build with Yasm's portable source code, replacing generated `config.h` from Autotools/CMake.

## Risks
These static settings can become stale as compilers or source requirements change. The Windows variants include an unusual commented `#undefine HAVE_STRICMP` spelling that is harmless as a comment but should not be copied into active preprocessor code.

## Test/Build Signals
Build success of the corresponding Visual Studio 2017/VC15 solution/makefile is the validation signal; compile errors in portability branches indicate stale macros.
