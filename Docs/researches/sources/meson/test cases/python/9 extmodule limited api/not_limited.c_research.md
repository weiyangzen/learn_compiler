# Research: sources/meson/test cases/python/9 extmodule limited api/not_limited.c

## Purpose
This C source belongs to the `9 extmodule limited api` fixture in the `python` Meson test family. It contributes a small helper API or compile/link surface to the fixture.

## Important APIs/Data Structures
Defined functions are `PyInit_not_limited`; declarations are `PyModule_Create`; preprocessor macros are none. Included headers are `Python.h`, `stdio.h`. The main data structures are simple scalar values, compile-time macros, and any external symbols declared for linkage.

## Control Flow
The visible control-flow signals are conditional checks, for-loops, and explicit return paths. For executable sources, Meson's test harness observes the process return code; for helper sources and headers, the build/link step is the primary execution path.

## Dependencies
This file depends on `Python.h`, `stdio.h`, `Python C API`. Companion `meson.build` files in the same fixture decide whether these dependencies arrive through include directories, direct source compilation, static libraries, shared libraries, or external dependency objects.

## Integration Points
The source integrates through Meson target declarations that compile it into an executable, static library, shared library, extension module, or generated-test helper. Its externally visible functions, `main`, macros, and include contract are the points consumed by sibling files in the same fixture.

## Risks
include search path ordering must select the intended header and link order must satisfy declarations from companion libraries.

## Test/Build Signals
Successful compilation is the first signal. When the file defines or participates in `main`, `meson test` should see the expected zero or non-zero exit status; when it is a helper/header, successful link or intentional configure failure is the relevant signal.
