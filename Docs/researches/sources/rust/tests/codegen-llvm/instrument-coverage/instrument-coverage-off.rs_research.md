# Research: sources/rust/tests/codegen-llvm/instrument-coverage/instrument-coverage-off.rs

## Purpose

`sources/rust/tests/codegen-llvm/instrument-coverage/instrument-coverage-off.rs` is a Rust `codegen-llvm` test for LLVM coverage instrumentation and coverage-disabled behavior. Local comments add context: Test that `-Cinstrument-coverage=off` does not add coverage instrumentation to LLVM IR. It is driven by compile flags `-Zno-profiler-runtime`; revisions `n no off false_ zero`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn some_function`, `fn some_other_function`. The test contains 2 FileCheck directives (CHECK-NOT: 2).

## Control Flow

The harness compiles exported or internal functions such as `some_function`, `some_other_function`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Zno-profiler-runtime LLVM source-based coverage instrumentation

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes.

## Test and Build Signals

Harness directives: `compile-flags: -Zno-profiler-runtime`; `revisions: n no off false_ zero`; `[n] compile-flags: -Cinstrument-coverage=n`; `[no] compile-flags: -Cinstrument-coverage=no`; `[off] compile-flags: -Cinstrument-coverage=off`; `[false_] compile-flags: -Cinstrument-coverage=false`; `[zero] compile-flags: -Cinstrument-coverage=0`. FileCheck validates 2 expected IR patterns; representative prefixes are `CHECK-NOT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
