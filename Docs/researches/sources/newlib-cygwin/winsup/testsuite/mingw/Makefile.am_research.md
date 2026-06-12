# Research: sources/newlib-cygwin/winsup/testsuite/mingw/Makefile.am

## Purpose
This Automake fragment builds test executables with the MinGW compiler rather than the default Cygwin compiler. It isolates mixed-toolchain tests that need Windows-native behavior.

## Important APIs and Data Structures
- `override CC = @MINGW_CC@` and `override CXX = @MINGW_CXX@` force configured MinGW compilers.
- `noinst_PROGRAMS = cygrun cygload winchild` declares uninstalled test binaries.
- `cygrun_SOURCES`, `cygload_SOURCES`, and `winchild_SOURCES` point to source files outside this subdirectory.
- `cygload_LDFLAGS` uses static linking, a custom entry point `cygloadCRTStartup`, and disables high-entropy VA.
- `winchild_LDFLAGS=-municode`; `winchild_LDADD=-lntdll`.

## Control Flow
Automake consumes this file to generate make rules. During a build, the configure-substituted MinGW compilers build the three declared programs with per-target source and linker settings.

## Dependencies
- GNU make and Automake.
- Configure variables `MINGW_CC` and `MINGW_CXX`.
- Source files `../cygrun.c`, `../winsup.api/cygload.cc`, and `../winsup.api/posix_spawn/winchild.c`.
- Windows/MinGW link support for `-lntdll`, `-municode`, and the custom entry point.

## Integration Points
The generated binaries support tests that must be Windows-native peers to Cygwin tests. `cygload` is tied to `winsup.api/cygload.cc` and its custom startup routine.

## Risks
- Misconfigured MinGW compiler substitutions will break only this sub-build.
- `cygload` depends on the exact exported startup symbol and linker entry-point spelling.
- Separate compiler selection exists because Automake handles per-language compiler switching poorly in one makefile, so build-system refactors must preserve this isolation.

## Test/Build Signals
- Successful `make` builds `cygrun`, `cygload`, and `winchild` as `noinst_PROGRAMS`.
- Link failures around `cygloadCRTStartup`, high-entropy VA flags, or `ntdll` are primary diagnostics for this file.
