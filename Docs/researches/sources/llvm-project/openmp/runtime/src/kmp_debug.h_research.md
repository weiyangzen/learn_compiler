# Research: sources/llvm-project/openmp/runtime/src/kmp_debug.h

## Purpose

`kmp_debug.h` declares the OpenMP runtime's debug and assertion macros. It centralizes build-time assertions, runtime assertions, trace channels, diagnostic printing, and debug-only dump wrappers, while compiling those facilities out or reducing them depending on `KMP_DEBUG` and `KMP_USE_ASSERT`.

## Important APIs/Data Structures

The header defines `KMP_BUILD_ASSERT`, declares `__kmp_dump_debug_buffer`, `__kmp_debug_assert`, `__kmp_debug_printf_stdout`, and `__kmp_debug_printf`, and exposes debug channel variables `kmp_a_debug` through `kmp_f_debug` plus `kmp_diag` under `KMP_DEBUG`.

Primary macros are `KMP_ASSERT`, `KMP_ASSERT2`, `KMP_DEBUG_ASSERT`, `KMP_DEBUG_ASSERT2`, `KMP_DEBUG_USE_VAR`, trace macros `KA_TRACE` through `KF_TRACE`, `K_DIAG`, and dump macros `KA_DUMP` through `KF_DUMP`.

## Control Flow

When assertions are enabled, `KMP_ASSERT` checks the condition and calls `__kmp_debug_assert` on failure. In debug builds it passes the condition string or explicit message; in non-debug assertion builds it passes a generic message. `KMP_DEBUG_ASSERT` only performs checks in debug builds. Without assertions, all assertion macros compile to no-ops except variable-use suppression.

When `KMP_DEBUG` is enabled, trace macros check their channel threshold and call `__kmp_debug_printf`; diagnostic output uses stdout through `__kmp_debug_printf_stdout`. Dump macros disable runtime execution through `__kmp_disable`, run the provided expression, and restore the previous state with `__kmp_enable`. Without `KMP_DEBUG`, trace and dump macros are no-ops.

## Dependencies

The header includes `<stdarg.h>` and relies on runtime functions implemented elsewhere: `__kmp_debug_assert` and debug printing in `kmp_debug.cpp`, and `__kmp_disable`/`__kmp_enable` from the runtime. It depends on configuration macros from generated `kmp_config.h` and surrounding runtime headers.

## Integration Points

This header is included widely by runtime sources, often indirectly through `kmp.h`. It is the main mechanism used by files such as `kmp_collapse.cpp` and `kmp_csupport.cpp` for internal invariant checks and trace output. The macros are intentionally cheap or absent in non-debug configurations, making them suitable for broad use in performance-sensitive runtime code.

## Risks

The assertion macros are statement-like `if` expansions without `do { } while (0)` wrapping, so call-site formatting matters in nested `if/else` contexts. Debug-only variable-use behavior differs by build, which can hide or expose unused-variable warnings. Trace arguments are passed as parenthesized printf tuples; misuse can compile poorly or evaluate expressions only in debug builds. Dump macros execute arbitrary expressions while runtime execution is disabled, so callers must avoid side effects that require normal runtime progress.

## Test/Build Signals

Builds should exercise assertion-enabled debug, assertion-enabled non-debug, and assertion-disabled configurations. Compile tests should catch macro use in common control-flow contexts, trace calls with varargs, and dump macro calls. Runtime diagnostics should verify channel thresholds, `K_DIAG` exact-level behavior, assertion message selection, and that no debug references remain unresolved in non-debug builds.
