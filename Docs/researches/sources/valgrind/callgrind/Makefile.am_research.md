# Research: sources/valgrind/callgrind/Makefile.am

## Purpose
This Automake file builds the Callgrind Valgrind tool, installs public helper scripts and headers, and distributes Callgrind documentation sources.

## Important APIs/Data Structures
Important build variables include `pkginclude_HEADERS`, `bin_SCRIPTS`, `noinst_HEADERS`, `noinst_PROGRAMS`, `CALLGRIND_SOURCES_COMMON`, and per-platform `callgrind_..._SOURCES`, `CPPFLAGS`, `CFLAGS`, `DEPENDENCIES`, `LDADD`, `LDFLAGS`, and `LINK`.

## Control Flow
The file includes common tool rules, declares documentation and scripts, builds one primary architecture-specific `callgrind-<arch>-<os>` executable, and conditionally builds a secondary-platform executable when configured. Each executable uses the common source list and a Valgrind-specific linker wrapper.

## Dependencies
It depends on Valgrind's tool build infrastructure, platform-specific Automake variables, LTO flags, `coregrind/link_tool_exe_<os>`, and Cachegrind headers via `-I$(top_srcdir)/cachegrind`.

## Integration Points
The source list ties together Callgrind modules such as `bb.c`, `bbcc.c`, `callstack.c`, `dump.c`, `events.c`, and `jumps.c`. Public tools `callgrind_annotate` and `callgrind_control` are installed as scripts.

## Risks
The comment says Callgrind sneaks in Cachegrind code, so include path compatibility is important. Adding a source file without updating `CALLGRIND_SOURCES_COMMON` breaks tool builds on all platforms.

## Test/Build Signals
Successful Valgrind build should produce the architecture-specific Callgrind executables and install `callgrind.h` plus helper scripts.
