# Research: sources/rust/library/core/src/ub_checks.rs

## Purpose

This file provides internal optional runtime checks for unsafe preconditions. It defines the `assert_unsafe_precondition!` macro and helper predicates used by unsafe core APIs to detect library or language undefined-behavior precondition violations in debug-oriented builds.

## Important APIs and Data Structures

- `assert_unsafe_precondition!` wraps a precondition expression in a generated `const fn precondition_check`.
- `check_library_ub` is re-exported from `intrinsics::ub_checks`.
- `check_language_ub()` disables language UB checks in const-eval and Miri, then combines with `intrinsics::ub_checks()`.
- `maybe_is_aligned_and_not_null`, `maybe_is_aligned`, `is_valid_allocation_size`, and `maybe_is_nonoverlapping` are reusable predicate helpers.

## Control Flow

Callers invoke the macro with a check kind, panic message, named argument list, and boolean expression. The macro evaluates arguments and only calls the generated check function if the selected UB-check intrinsic says checks are enabled. The check function panics without unwinding if the precondition is false, using a message that identifies an unsafe precondition violation.

Language UB checks are skipped during const evaluation and in Miri so interpreter diagnostics can report the underlying UB more directly. Alignment and overlap helpers use `const_eval_select` to return approximate permissive results in const contexts and real pointer checks at runtime.

## Dependencies

The file depends on `crate::intrinsics`, especially `const_eval_select` and `ub_checks`, and on `core::panicking` through the macro expansion. Pointer helper functions rely on pointer alignment, null checks, address extraction, and checked multiplication.

## Integration Points

Unsafe APIs across `core` can use this macro to express contracts without forcing checks into optimized builds. The generated check function is deliberately `#[rustc_no_mir_inline]`, `#[inline]`, `#[rustc_nounwind]`, and `#[track_caller]` to balance diagnostics, code generation, and compile-time cost.

## Risks

Choosing `check_language_ub` for a library-only precondition can hide a check in const-eval/Miri. Choosing `check_library_ub` for language UB can degrade diagnostics and const-eval performance. Helper functions that return `true` in const contexts must only be used through the macro pattern where such approximation is intended. `maybe_is_nonoverlapping` must correctly handle `size * count` overflow before address-distance comparison.

## Test and Build Signals

Useful signals include debug-mode tests that trigger precondition panics, Miri tests that confirm language UB diagnostics are not masked, and optimized builds that confirm checks are eliminated when disabled. Compile-time performance is also a signal because the file is designed to avoid MIR inlining and excess debuginfo overhead.
