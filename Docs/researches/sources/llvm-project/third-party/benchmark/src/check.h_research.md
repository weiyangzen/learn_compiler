# Research: sources/llvm-project/third-party/benchmark/src/check.h

## Purpose
Defines the internal checking/assertion mechanism used throughout benchmark implementation files.

## Important APIs/Data Structures
Declares `AbortHandlerT`, `GetAbortHandler`, `CallAbortHandler`, `CheckHandler`, `BENCHMARK_NOEXCEPT` macros, and check macros `BM_CHECK`, `BM_CHECK_EQ`, `BM_CHECK_NE`, comparison helpers, and floating-point check helpers.

## Control Flow
When `NDEBUG` is not defined, a failing `BM_CHECK` constructs `CheckHandler`, streams file/function/line and custom text into the error log, and aborts when the temporary is destroyed. In `NDEBUG`, all checks return a null log and do not evaluate as fatal validation.

## Dependencies
Depends on `<cmath>`, `<cstdlib>`, `<ostream>`, `benchmark/export.h`, `internal_macros.h`, and `log.h`.

## Integration Points
Used by registration, runner, range generation, flag parsing, color formatting, barrier logic, and complexity code to enforce internal preconditions.

## Risks
Many correctness checks vanish in release builds, so callers must not rely on checks for user input hardening. The destructor is intentionally noreturn and may trigger compiler warnings on some platforms. The macro form can evaluate expressions differently than ordinary functions if side effects are embedded.

## Test/Build Signals
Signals include debug-build failure behavior with logged context, release-build compilation with checks elided, and custom abort-handler tests.
