# Research: sources/yasm/m4/Makefile.inc

## Purpose
Distributes the m4 macro files with the automake build.

## Important APIs/Data Structures
The important data is the `EXTRA_DIST` list of m4 files, including gettext, iconv, integer type, Python, Cython, and size probes.

## Control Flow
Automake reads the fragment and adds each macro file to distribution tarballs; there is no runtime control flow.

## Dependencies
Automake makefile inclusion and the listed macro files.

## Integration Points
Integrates the configure macro inventory with source distribution packaging.

## Risks
Risk is omitting a macro used by `configure.ac`, causing generated release tarballs to fail autoreconf/configure.

## Test/Build Signals
Build signal is `make dist` or autoreconf finding all referenced macros.
