# Research: sources/newlib-cygwin/newlib/libm/math/Makefile.inc

## Purpose
Lists the portable fdlibm/newlib math sources that are built into libm, including double, float, long-double, wrapper, support, and documentation inputs.

## Important APIs/Data Structures
Important build variables are `%C%_src`, `%C%_fsrc`, `%C%_lsrc`, `libm_a_SOURCES`, `LIBM_CHEWOUT_FILES`, and `LIBM_CHAPTERS`.

## Control Flow
The fragment groups source files by precision/category, appends them to the libm archive, and lists documentation extraction inputs.

## Dependencies
Depends on newlib make substitution variables `%C%` and `%D%` and on the math source files named in the fragment.

## Integration Points
This is the central build integration point for the portable math directory, including many sources represented in this work item.

## Risks
Source-list omissions or stale documentation lists can cause missing symbols or incomplete generated docs. Because this fragment spans many routines, unrelated edits can have broad build impact.

## Test/Build Signals
Build signal is successful makefile generation and archive compilation. A useful validation is comparing listed sources against expected public math symbols for both float and double variants.

## Source Notes
The listed source has 66 lines. Local includes: None visible in this file.. Local exported/defined functions detected: None visible in this file..

