# Research: sources/newlib-cygwin/include/alloca-conf.h

## Purpose
This header centralizes portable `alloca` availability handling. It combines Autoconf-era recommendations with extra checks for `C_ALLOCA`, allowing code to use `alloca` across systems with native headers, compiler builtins, pragmas, or declarations.

## Important APIs/Data Structures
The public surface is the `alloca` macro or declaration. If `HAVE_ALLOCA_H` is defined and `C_ALLOCA` is not, it includes `<alloca.h>`. For GCC without `C_ALLOCA`, it defines `alloca` as `__builtin_alloca` when not already defined. For MSVC it includes `<malloc.h>` and maps `alloca` to `_alloca`. For AIX it emits `#pragma alloca`. Otherwise it declares `alloca` with `size_t`, `void *`, or legacy `char *` signatures depending on compiler and header availability.

## Control Flow
The preprocessor walks a cascade of platform checks. Native alloca header support has priority, followed by GCC builtin support, AIX pragma support, MSVC `_alloca`, and finally explicit declarations. `C_ALLOCA` disables native and builtin paths so code using a replacement implementation can avoid conflicts.

## Dependencies
This header includes `"config.h"` and depends on feature macros such as `HAVE_ALLOCA_H`, `HAVE_STDDEF_H`, `C_ALLOCA`, `_AIX`, `_MSC_VER`, `__GNUC__`, `__STDC__`, `__hpux`, and `__cplusplus`. It may include `<alloca.h>`, `<malloc.h>`, or `<stddef.h>`.

## Integration Points
It is intended for source files that need stack allocation but cannot assume a uniform host compiler or C library. It integrates with Autoconf tests that define the feature macros and with any replacement `alloca` implementation selected by `C_ALLOCA`.

## Risks
`alloca` is inherently nonstandard and stack-size-sensitive. Incorrect `config.h` feature detection can cause conflicting declarations or a missing declaration. The AIX pragma has placement constraints, so moving this include below non-preprocessor code could break older AIX compilers.

## Test/Build Signals
Compile-time success across GCC, MSVC, AIX-like, and plain C configurations is the main signal. A focused test is a translation unit that includes this header and calls `alloca`, built with representative definitions for `HAVE_ALLOCA_H`, `C_ALLOCA`, and `HAVE_STDDEF_H`.
