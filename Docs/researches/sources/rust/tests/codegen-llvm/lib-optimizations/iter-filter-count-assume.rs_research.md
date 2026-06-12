# Research: sources/rust/tests/codegen-llvm/lib-optimizations/iter-filter-count-assume.rs

## Purpose

`sources/rust/tests/codegen-llvm/lib-optimizations/iter-filter-count-assume.rs` is a Rust `codegen-llvm` test for standard-library optimization codegen and removal of unnecessary checks or loops. Local comments add context: Similar to how we `assume` that `slice::Iter::position` is within the length, check that `count` also does that for `TrustedLen` iterators. It is driven by compile flags `-Copt-level=3`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn filter_count_untrusted`, `fn filter_count_trusted`. Checked LLVM symbols include `filter_count_untrusted`, `filter_count_trusted`, `llvm.assume`. The test contains 12 FileCheck directives (CHECK-NOT: 4, CHECK: 3, CHECK-NEXT: 3, CHECK-LABEL: 2).

## Control Flow

The harness compiles exported or internal functions such as `filter_count_untrusted`, `filter_count_trusted`. Notable control-flow constructs or call sites include `for`, `.iter(`, `unwrap`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3`; `edition: 2024`. FileCheck validates 12 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NOT`, `CHECK`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
