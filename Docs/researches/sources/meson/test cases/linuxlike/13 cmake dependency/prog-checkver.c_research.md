# Research: sources/meson/test cases/linuxlike/13 cmake dependency/prog-checkver.c

## Purpose
This C source belongs to the `13 cmake dependency` fixture in the `linuxlike` Meson test family. It provides the executable entry point for the fixture.

## Important APIs/Data Structures
Defined functions are `check_version`, `main`; declarations are none; preprocessor macros are none. Included headers are `zlib.h`, `stdbool.h`, `stdio.h`, `string.h`. The main data structures are simple scalar values, compile-time macros, and any external symbols declared for linkage.

## Control Flow
The visible control-flow signals are conditional checks and explicit return paths. For executable sources, Meson's test harness observes the process return code; for helper sources and headers, the build/link step is the primary execution path.

## Dependencies
This file depends on `zlib.h`, `stdbool.h`, `stdio.h`, `string.h`, `zlib symbols`. Companion `meson.build` files in the same fixture decide whether these dependencies arrive through include directories, direct source compilation, static libraries, shared libraries, or external dependency objects.

## Integration Points
The source integrates through Meson target declarations that compile it into an executable, static library, shared library, extension module, or generated-test helper. Its externally visible functions, `main`, macros, and include contract are the points consumed by sibling files in the same fixture.

## Risks
exit status is the observable contract for the Meson test and include search path ordering must select the intended header.

## Test/Build Signals
Successful compilation is the first signal. When the file defines or participates in `main`, `meson test` should see the expected zero or non-zero exit status; when it is a helper/header, successful link or intentional configure failure is the relevant signal.
