# Research: sources/llvm-project/polly/lib/External/isl/isl_test_cpp-checked-conversion.cc

## Purpose
This file tests conversion between the default exception-based C++ bindings and the checked bindings that return null/error objects. Its main focus is preserving semantics when moving objects through `isl::check` and `isl::uncheck`.

## Important APIs/Data Structures
The test uses `isl::set`, `isl::checked::set`, `isl::check`, and `isl::uncheck`. `check_conversion_null` verifies that unchecking a null checked object raises an `isl::exception`. `f_checked` and `f_unchecked` are compile-time probes for argument compatibility. `check_conversion_equal` confirms round-trip equality through `set.is_equal`.

## Control Flow
`main` allocates an isl context, sets `ISL_ON_ERROR_ABORT`, and calls `check_conversion`. That wrapper runs null conversion, function-call conversion, and round-trip equality tests before freeing the context.

## Dependencies
It includes `isl/ctx.h`, `isl/options.h`, and `isl/cpp-checked-conversion.h`. It also depends on exception support from the default C++ bindings because null unchecking must raise an `isl::exception`.

## Integration Points
The file exercises the seam between two generated C++ binding modes. It verifies that callers can explicitly pass unchecked objects to checked APIs and checked objects back to unchecked APIs without losing object identity or bypassing null checks.

## Risks
The dummy function-call tests only validate compile-time compatibility for `set`; other object families may still regress separately. The null conversion test assumes exception behavior from the unchecked side and would need adjustment if the binding policy changes.

## Test/Build Signals
Build failure indicates broken declarations or conversion overloads. Runtime failure occurs through `isl_die` if an exception is missing or a round-tripped set is not equal to the original.
