# Research: sources/rust/tests/codegen-llvm/instrument-coverage/instrument-coverage.rs

## Purpose

`sources/rust/tests/codegen-llvm/instrument-coverage/instrument-coverage.rs` is a Rust `codegen-llvm` test for LLVM coverage instrumentation and coverage-disabled behavior. Local comments add context: Test that `-Cinstrument-coverage` creates expected __llvm_profile_filename symbol in LLVM IR. It is driven by compile flags `-Zno-profiler-runtime`; revisions `default y yes on true_ all`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn some_function`, `fn some_other_function`. Checked LLVM symbols include `__llvm_coverage_mapping`, `__llvm_profile_filename`. The test contains 2 FileCheck directives (CHECK-DAG: 2).

## Control Flow

The harness compiles exported or internal functions such as `some_function`, `some_other_function`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Zno-profiler-runtime LLVM source-based coverage instrumentation

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes.

## Test and Build Signals

Harness directives: `compile-flags: -Zno-profiler-runtime`; `revisions: default y yes on true_ all`; `[default] compile-flags: -Cinstrument-coverage`; `[y] compile-flags: -Cinstrument-coverage=y`; `[yes] compile-flags: -Cinstrument-coverage=yes`; `[on] compile-flags: -Cinstrument-coverage=on`; `[true_] compile-flags: -Cinstrument-coverage=true`; `[all] compile-flags: -Cinstrument-coverage=all`. FileCheck validates 2 expected IR patterns; representative prefixes are `CHECK-DAG`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
