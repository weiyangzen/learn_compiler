# Research: sources/nasm/autoconf/m4/pa_option_profiling.m4

## Purpose
Adds profiling flags when requested by configure.

## Important APIs/data structures
Defines `PA_OPTION_PROFILING(with_profiling, without_profiling)`, though only the enabled action is used.

## Control flow
Uses `PA_ARG_ENABLED(profiling, ...)` and probes `-pg` through `PA_ADD_LANGFLAGS` when enabled.

## Dependencies
Depends on `PA_ARG_ENABLED` and `PA_ADD_LANGFLAGS`.

## Integration points
Called near debug option setup in `configure.ac`.

## Risks
`-pg` can affect link requirements and runtime behavior; not all compilers or platforms support it.

## Test/build signals
`./configure --enable-profiling` should add `-pg` only when accepted and build/link successfully.
