# Research: sources/nasm/autoconf/m4/pa_have_func_name.m4

## Purpose
Detects compiler support for a function-name constant such as `__func__` or `__FUNCTION__`.

## Important APIs/data structures
Defines `PA_HAVE_FUNC_NAME`; cache variable is `pa_cv_func_name`.

## Control flow
Links test programs returning each candidate name constant. On success, defines `HAVE_FUNC_NAME` and maps `__func__` to the alternate spelling if needed.

## Dependencies
Uses Autoconf cache and link macros.

## Integration points
Called from `configure.ac`; source diagnostics and assertion helpers can use a consistent `__func__` spelling.

## Risks
Some compilers expose constants only in certain language modes. Mapping `__func__` globally can conflict if a compiler partially supports it.

## Test/build signals
Config headers should define `HAVE_FUNC_NAME` on modern compilers. Assertion/panic builds should include function names.
