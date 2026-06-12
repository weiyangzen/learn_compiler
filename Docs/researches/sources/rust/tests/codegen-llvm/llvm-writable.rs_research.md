# Research: sources/rust/tests/codegen-llvm/llvm-writable.rs

## Purpose

`sources/rust/tests/codegen-llvm/llvm-writable.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `llvm-writable` test. Local comments add context: ! The tests here test that the `-Zllvm-writable` flag and ! the `#[rustc_no_writable]` attribute have the desired effect. It is driven by compile flags `-Copt-level=3 -C no-prepopulate-passes -Zllvm-writable`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(rustc_attrs, unsafe_pinned)`. Declared items: `fn mutable_borrow`, `fn mutable_unsafe_borrow`, `fn option_borrow_mut`, `fn box_moved`, `fn unsafe_pinned_borrow_mut`, `fn mutable_borrow_no_writable`. Checked LLVM symbols include `mutable_borrow`, `mutable_unsafe_borrow`, `option_borrow_mut`, `box_moved`, `unsafe_pinned_borrow_mut`, `mutable_borrow_no_writable`. The test contains 6 FileCheck directives (CHECK: 6).

## Control Flow

The harness compiles exported or internal functions such as `mutable_borrow`, `mutable_unsafe_borrow`, `option_borrow_mut`, `box_moved`, `unsafe_pinned_borrow_mut`, `mutable_borrow_no_writable`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -C no-prepopulate-passes -Zllvm-writable unstable feature gates: rustc_attrs, unsafe_pinned allocation types from `alloc`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3 -C no-prepopulate-passes -Zllvm-writable`. FileCheck validates 6 expected IR patterns; representative prefixes are `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
