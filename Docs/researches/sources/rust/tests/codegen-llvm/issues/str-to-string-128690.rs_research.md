# Research: sources/rust/tests/codegen-llvm/issues/str-to-string-128690.rs

## Purpose

`sources/rust/tests/codegen-llvm/issues/str-to-string-128690.rs` is a Rust `codegen-llvm` test for a regression scenario for a previously reported rustc LLVM-codegen or optimization issue. Local comments add context: ! Make sure str::to_string is specialized not to use fmt machinery. This is a known performance cliff because of the macro-generated It is driven by compile flags `-C opt-level=3 -Z merge-functions=disabled`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn one_ref`, `fn two_ref`, `fn thirteen_ref`, `fn fourteen_ref`. Checked LLVM symbols include `one_ref`, `two_ref`, `thirteen_ref`, `fourteen_ref`. The test contains 8 FileCheck directives (CHECK-LABEL: 4, CHECK-NOT: 3, CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `one_ref`, `two_ref`, `thirteen_ref`, `fourteen_ref`. Notable control-flow constructs or call sites include `match`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C opt-level=3 -Z merge-functions=disabled

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. Its integration value is preventing regressions in the specific historical optimization/codegen scenario encoded by the file name and checks.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change. As a regression test, simplifying the Rust source can accidentally stop covering the original failure mode.

## Test and Build Signals

Harness directives: `compile-flags: -C opt-level=3 -Z merge-functions=disabled`. FileCheck validates 8 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NOT`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
