# Research: sources/newlib-cygwin/libgloss/wince/Makefile.inc

## Purpose

This automake fragment builds the WinCE GDB stub executable from the GDB source tree.

## Important APIs/Data Structures

- Computes `gdbdir` from `@srcdir@`.
- Adds `gdbdir` to `VPATH`.
- Adds `%D%/stub.exe` to `bin_PROGRAMS`.
- Uses source `wince-stub.c`, GDB include path, `-lwinsock`, and `$(WINCE_STUB_LIBS)`.

## Control Flow

Automake expands the fragment so the WinCE stub program is compiled and linked during the configured build.

## Dependencies

It depends on the adjacent GDB source directory and the configure-substituted `WINCE_STUB_LIBS` variable.

## Integration Points

This is the build integration point for producing a host/target stub executable rather than a libgloss archive.

## Risks

The source file is outside this work item; if VPATH or `gdbdir` is wrong, the build cannot find `wince-stub.c`. Winsock library choices must match the target.

## Test/Build Signals

Build signals are `stub.exe` in `bin_PROGRAMS`, successful GDB include resolution, and a link line containing `-lwinsock` plus any target-specific socket library.
