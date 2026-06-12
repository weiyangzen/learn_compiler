# Research: sources/rust/tests/ui/backtrace/dylib-dep.rs

## Purpose

`sources/rust/tests/ui/backtrace/dylib-dep.rs` is a run-pass regression for panic backtrace emission, symbolization, subprocess behavior, and debug-info handling, centered on dylib dep. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `verify`, `foo`, `main`, `outer`, `inner`, `inner_inlined`, `inner_further_inlined`.
- constants/statics: `str`.
- macros: `pos`, `check`.
- type aliases: `Pos`.
- attributes/features: `allow(improper_ctypes)`, `allow(improper_ctypes_definitions)`, `collapse_debuginfo(yes)`, `link_name = "foo"`, `inline(never)`, `inline(always)`.

## Control flow

The test is organized around entry through `main`, iterator loop, while-loop condition/body typing. Representative calls or macros include `libraries`, `allow`, `macro_rules`, `file`, `line`, `collapse_debuginfo`, `verify`, `pos`, `Backtrace::capture`, `eprintln`, and 19 more. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

imports `std::backtrace::Backtrace`; external crates `dylib_dep_helper`, `auxiliary`; standard library APIs.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away platform and harness directives are part of the test contract panic formatting and symbol names are target- and debug-info-sensitive unsafe operations are deliberately present and must not hide the compiler behavior under test

## Test/build signals

compiletest directives: `ignore-android FIXME #17520`, `ignore-fuchsia Backtraces not symbolized`, `ignore-musl musl doesn't support dynamic libraries (at least when the original test was written).`, `ignore-ios needs the `.dSYM` files to be moved to the device`, `ignore-tvos needs the `.dSYM` files to be moved to the device`, `ignore-watchos needs the `.dSYM` files to be moved to the device`, `ignore-visionos needs the `.dSYM` files to be moved to the device`, `needs-unwind`, `ignore-backends: gcc`, `compile-flags: -g -Copt-level=0 -Cstrip=none -Cforce-frame-pointers=yes`, `ignore-emscripten Requires custom symbolization code`, `run-pass`; runtime assertions are present.
