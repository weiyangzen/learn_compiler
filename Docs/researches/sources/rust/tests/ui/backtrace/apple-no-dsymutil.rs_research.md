# Research: sources/rust/tests/ui/backtrace/apple-no-dsymutil.rs

## Purpose

`sources/rust/tests/ui/backtrace/apple-no-dsymutil.rs` is a run-pass regression for panic backtrace emission, symbolization, subprocess behavior, and debug-info handling, centered on apple no dsymutil. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `main`.
- attributes/features: `inline(never)`.

## Control flow

The test is organized around entry through `main`, subprocess execution, panic path. Representative calls or macros include `inline`, `main`, `std::env::args`, `collect`, `len`, `println`, `std::backtrace::Backtrace::force_capture`, `Command::new`, `env`, `arg`, and 9 more. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

imports `std::process::Command`, `std::str`; standard library APIs.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away platform and harness directives are part of the test contract panic formatting and symbol names are target- and debug-info-sensitive

## Test/build signals

compiletest directives: `run-pass`, `compile-flags:-Cstrip=none`, `compile-flags:-g -Csplit-debuginfo=unpacked`, `only-apple`, `ignore-remote needs the compiler-produced `.o` file to be copied to the device`.
