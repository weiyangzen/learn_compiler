# Research: sources/rust/tests/codegen-llvm/iter-repeat-n-trivial-drop.rs

## Purpose

`sources/rust/tests/codegen-llvm/iter-repeat-n-trivial-drop.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `iter-repeat-n-trivial-drop` test. Local comments add context: For a type where `Drop::drop` doesn't do anything observable and a clone is the same as a move, make sure that the extra case for the last item disappears. It is driven by compile flags `-C opt-level=3`; constraints `only-x86_64`; `needs-deterministic-layouts`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(iter_repeat_n)`. Declared items: `struct NotCopy`, `fn drop`, `fn iter_repeat_n_next`, `fn vec_extend_via_iter_repeat_n`, `fn array_repeat_not_copy`. Checked LLVM symbols include `iter_repeat_n_next`, `vec_extend_via_iter_repeat_n`, `llvm.memset.p0.i64`, `array_repeat_not_copy`. The test contains 25 FileCheck directives (CHECK: 11, CHECK-NEXT: 6, CHECK-NOT: 4, CHECK-LABEL: 3, CHECK-SAME: 1).

## Control Flow

The harness compiles exported or internal functions such as `drop`, `iter_repeat_n_next`, `vec_extend_via_iter_repeat_n`, `array_repeat_not_copy`. Notable control-flow constructs or call sites include `for`, `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C opt-level=3 unstable feature gates: iter_repeat_n allocation types from `alloc`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -C opt-level=3`; `only-x86_64`; `needs-deterministic-layouts`. FileCheck validates 25 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-NOT`, `CHECK`, `CHECK-SAME`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
