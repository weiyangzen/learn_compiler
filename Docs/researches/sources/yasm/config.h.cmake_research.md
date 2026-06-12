# Research: sources/yasm/config.h.cmake

## Purpose
This template produces `config.h` for Yasm CMake builds.

## Important APIs/Data Structures
It contains `#cmakedefine` placeholders for build/shared/NLS and feature checks, package identity macros using `@PACKAGE_STRING@` and `@PACKAGE_VERSION@`, `VERSION`, and `CPP_PROG`.

## Control Flow
`ConfigureChecks.cmake` calls `CONFIGURE_FILE`, replacing CMake variables and converting detected features into active or inactive preprocessor definitions.

## Dependencies
Depends on CMake configure substitution and variables populated by top-level `CMakeLists.txt` and `ConfigureChecks.cmake`.

## Integration Points
Integrated into all CMake-compiled Yasm sources through `HAVE_CONFIG_H`, matching the role of Autoconf-generated `config.h`.

## Risks
Missing feature placeholders can cause CMake builds to diverge from Autotools builds. The template has a typo in the `messsage` comment, harmless but visible.

## Test/Build Signals
Generated `config.h` content and successful compilation of conditional source paths are the main signals.
