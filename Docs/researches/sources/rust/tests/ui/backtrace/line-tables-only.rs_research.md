# Research: sources/rust/tests/ui/backtrace/line-tables-only.rs

## Purpose

`sources/rust/tests/ui/backtrace/line-tables-only.rs` is a run-pass regression for panic backtrace emission, symbolization, subprocess behavior, and debug-info handling, centered on line tables only. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `assert_contains`, `main`.
- attributes/features: `cfg(not(all(target_pointer_width = "32", target_env = "msvc")))`.

## Control flow

The test is organized around entry through `main`, iterator loop. Representative calls or macros include `assert_contains`, `FIXME`, `symbols`, `format`, `eprintln`, `assert`, `contains`, `to_string`, `main`, `std::env::set_var`, and 4 more. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

imports `std::backtrace::Backtrace`; external crates `line_tables_only_helper`; compiletest auxiliary builds `line-tables-only-helper.rs`; standard library APIs.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- the test links against auxiliary crates named by `aux-build`.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away platform and harness directives are part of the test contract panic formatting and symbol names are target- and debug-info-sensitive

## Test/build signals

compiletest directives: `run-pass`, `compile-flags: -Cstrip=none -Cdebuginfo=line-tables-only`, `ignore-android FIXME #17520`, `ignore-fuchsia Backtraces not symbolized`, `ignore-emscripten Requires custom symbolization code`, `ignore-ios needs the `.dSYM` files to be moved to the device`, `ignore-tvos needs the `.dSYM` files to be moved to the device`, `ignore-watchos needs the `.dSYM` files to be moved to the device`, `ignore-visionos needs the `.dSYM` files to be moved to the device`, `needs-unwind`, `aux-build: line-tables-only-helper.rs`; runtime assertions are present.
