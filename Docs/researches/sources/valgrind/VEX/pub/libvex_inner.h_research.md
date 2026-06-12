# Research: sources/valgrind/VEX/pub/libvex_inner.h

## Purpose
`libvex_inner.h` provides a small public utility for code that needs different behavior when Valgrind runs as an "inner" Valgrind under an outer Valgrind. It centralizes conditional compilation of client requests used to annotate inner Valgrind behavior for outer tools.

## Important APIs/data structures
The main API is the `INNER_REQUEST(__zza)` macro. When `ENABLE_INNER` and `ENABLE_INNER_CLIENT_REQUEST` are defined, the macro expands to its argument. Otherwise, it expands to `do {} while (0)`. `ENABLE_INNER_CLIENT_REQUEST` is defined by default inside the `ENABLE_INNER` branch and can be undefined to build an inner Valgrind without annotations.

## Control flow
All behavior is compile-time preprocessor control flow. Code can wrap tool-specific client requests inside `INNER_REQUEST(...)`; those requests either compile into the program or are erased to a no-op statement depending on build flags.

## Dependencies
The header has no includes and no runtime dependencies. The comments refer to client request headers such as memcheck or helgrind headers and to developer documentation, but this file only provides the gating macro.

## Integration points
Valgrind core or tool code includes this header when it needs annotations that should exist only in inner-Valgrind builds. It helps outer tools find relevant errors in the inner Valgrind while avoiding those client requests in normal builds.

## Risks
Because the macro may erase its argument, wrapped expressions must not contain side effects required for normal program behavior. Build configuration controls semantics, so inconsistent `ENABLE_INNER` settings can silently remove or include annotations. The argument is expanded directly when enabled, so it must be syntactically valid as a statement.

## Test/build signals
Build signals include compiling both with and without `ENABLE_INNER`. In enabled builds, inspection or tests should show the wrapped client request is present; in normal builds, it should compile away cleanly without unused-result or syntax issues.
