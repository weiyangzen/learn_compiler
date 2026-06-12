# Research: sources/meson/test cases/snippets/1 symbol visibility header/subprojects/sub/mylib/lib-static-only.h

## Purpose
This C header source belongs to the `1 symbol visibility header/subprojects/sub/mylib` fixture in the `snippets` Meson test family. It is a header-side contract used by companion sources in the same fixture.

## Important APIs/Data Structures
Defined functions are none; declarations are `do_stuff`; preprocessor macros are none. Included headers are `mylib/apiconfig-static-only.h`. The main data structures are simple scalar values, compile-time macros, and any external symbols declared for linkage.

## Control Flow
The visible control-flow signals are straight-line compilation or declarations only. For executable sources, Meson's test harness observes the process return code; for helper sources and headers, the build/link step is the primary execution path.

## Dependencies
This file depends on `mylib/apiconfig-static-only.h`. Companion `meson.build` files in the same fixture decide whether these dependencies arrive through include directories, direct source compilation, static libraries, shared libraries, or external dependency objects.

## Integration Points
The source integrates through Meson target declarations that compile it into an executable, static library, shared library, extension module, or generated-test helper. Its externally visible functions, `main`, macros, and include contract are the points consumed by sibling files in the same fixture.

## Risks
include search path ordering must select the intended header and link order must satisfy declarations from companion libraries.

## Test/Build Signals
Successful compilation is the first signal. When the file defines or participates in `main`, `meson test` should see the expected zero or non-zero exit status; when it is a helper/header, successful link or intentional configure failure is the relevant signal.
