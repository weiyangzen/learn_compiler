# Research: sources/llvm-project/third-party/benchmark/src/check.cc

## Purpose
Provides the storage and accessor for the process-wide abort handler used by failing `BM_CHECK` assertions.

## Important APIs/Data Structures
Defines static `AbortHandlerT* handler = &std::abort` and implements `internal::GetAbortHandler()`.

## Control Flow
Failing checks in `check.h` call `CallAbortHandler`, which invokes the function pointer returned by `GetAbortHandler` and then calls `std::abort` as a noreturn fallback.

## Dependencies
Depends on `check.h` and the C runtime abort function.

## Integration Points
All internal `BM_CHECK` macros route through this handler in non-`NDEBUG` builds. Tests can replace the handler through the returned reference to observe or intercept fatal checks.

## Risks
The abort handler is a global mutable function pointer with no synchronization. In release builds, `BM_CHECK` compiles to a null log, so many validations disappear and this handler is unused.

## Test/Build Signals
Signals include fatal-check tests that install a custom abort handler, default abort behavior, and linkage of the exported accessor in shared-library builds.
