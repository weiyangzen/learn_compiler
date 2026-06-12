# Research: sources/nasm/autoconf/m4/pa_common_attributes.m4

## Purpose
Runs the common suite of compiler function-attribute checks used by NASM portability macros.

## Important APIs/data structures
Defines `PA_COMMON_ATTRIBUTES`. Probes attributes including `noreturn`, `returns_nonnull`, `malloc`, `alloc_size`, `sentinel`, `format`, `const`, `unsequenced`, `reproducible`, `pure`, `cold`, `maybe_unused`, `unused`, and `error`.

## Control flow
Adds `-Werror=attributes` if accepted, then invokes `PA_FUNC_ATTRIBUTE` or `PA_FUNC_ATTRIBUTE_ERROR` for each supported attribute family.

## Dependencies
Depends on `PA_ADD_CPPFLAGS`, `PA_FUNC_ATTRIBUTE`, and `PA_FUNC_ATTRIBUTE_ERROR`.

## Integration points
Feeds generated macros in `config/unconfig.h`, allowing source annotations to collapse to empty on unsupported compilers.

## Risks
New or rare attributes such as `unsequenced` and `reproducible` may trigger compiler-specific warnings. Probe results must match both direct function and pointer attribute support.

## Test/build signals
Configure should emit per-attribute support results; generated config should define matching `HAVE_FUNC_ATTRIBUTE_*` macros.
