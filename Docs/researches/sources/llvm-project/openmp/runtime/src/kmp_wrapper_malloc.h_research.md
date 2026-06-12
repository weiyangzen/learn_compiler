# Research: sources/llvm-project/openmp/runtime/src/kmp_wrapper_malloc.h

## Purpose
This header provides OS-independent allocation declarations and debug-friendly allocation wrapper macros. It smooths over `alloca` differences and optionally carries source-location information through allocation wrappers in debug builds.

## Important APIs/data structures
The important macros are `KMP_SRC_LOC_DECL`, `KMP_SRC_LOC_PARM`, `KMP_SRC_LOC_CURR`, `malloc_src_loc(args)`, and `free_src_loc(args)`. In Windows MSVC debug CRT builds it also redefines `malloc`, `calloc`, `realloc`, and `free` to debug CRT variants using `KMP_MEM_BLOCK`.

## Control flow
At preprocessing time the header selects the right `alloca` include or alias for Windows, BSD-like systems, and Unix. It then configures source-location macros differently for `KMP_DEBUG` versus release, and uses nested macros so calls can keep the same syntax whether debug arguments are present or absent.

## Dependencies
The header includes `<stdlib.h>` and `kmp_os.h`, then conditionally includes `<malloc.h>`, `<alloca.h>`, or `<crtdbg.h>`. It depends on OS macros and `KMP_DEBUG`, `_DEBUG`, `KMP_MSVC_COMPAT`, and `__MINGW32__`.

## Integration points
Runtime allocation wrappers can declare internal functions with `KMP_SRC_LOC_DECL`, pass location metadata with `KMP_SRC_LOC_PARM`, and expose public macros that use `KMP_SRC_LOC_CURR`. This preserves useful leak-report locations while allowing release builds to avoid extra arguments.

## Risks
Macro-based wrapping can surprise code that expects raw `malloc` names, especially on Windows debug builds where standard functions are redefined. The `malloc_src_loc(args)` style is unusual and requires callers to include all arguments inside one macro argument list. Unsupported OS targets fail at preprocessing.

## Test/build signals
Debug and release builds should compile the same allocation wrappers with and without source-location parameters. Windows MSVC debug builds should verify CRT leak reporting points at the original call site. Unix and BSD builds should confirm `alloca` is declared without duplicate or missing declarations.
