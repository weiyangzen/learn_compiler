# Research: sources/yasm/modules/Makefile.inc

## Purpose
Automake include fragment for the standard module tree.

## Important APIs/Data Structures
Lists module-category `Makefile.inc` files in `EXTRA_DIST` and includes arch, list format, parser, preprocessor, debug format, and object format fragments.

## Control Flow
Automake processes this file to add category fragments to the build and distribution.

## Dependencies
Depends on each included module category fragment existing at the listed paths.

## Integration Points
Integrates module sources/tests/manpages into the non-CMake build.

## Risks
Risk is a missing include or distribution entry causing release tarballs or builds to omit a module category.

## Test/Build Signals
Build signal is Automake successfully including every fragment and distributing the module tree.
