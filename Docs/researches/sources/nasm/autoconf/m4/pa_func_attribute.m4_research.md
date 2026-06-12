# Research: sources/nasm/autoconf/m4/pa_func_attribute.m4

## Purpose
Probes support for a GCC-style function attribute on direct functions and function pointers, then emits fallback wrapper macros.

## Important APIs/data structures
Defines `_PA_FUNC_ATTRIBUTE`, `_PA_FUNC_PTR_ATTRIBUTE`, and `PA_FUNC_ATTRIBUTE`. Uses generated macro names such as `HAVE_FUNC_ATTRIBUTE_*`, `HAVE_FUNC_PTR_ATTRIBUTE_*`, and caller-visible wrappers like `pure_func` or `format_func3`.

## Control flow
Builds test source containing attributed declarations and calls, compiles it, defines support macros on success, and appends `AH_BOTTOM` definitions that map wrapper macros to `ATTRIBUTE(...)` or empty.

## Dependencies
Depends on `PA_ATTRIBUTE_SYNTAX`, Autoconf compile tests, and symbol generation via `PA_SYM`.

## Integration points
Used by `PA_COMMON_ATTRIBUTES`; output feeds `config/config.h.in` and ultimately `config/unconfig.h`.

## Risks
Direct-function and function-pointer support can differ. Attribute options and generated wrapper arity must stay consistent or annotations become syntactically invalid.

## Test/build signals
Configure logs show separate checks for direct and pointer attributes. Regenerated `unconfig.h` should contain wrapper macros matching probe outputs.
