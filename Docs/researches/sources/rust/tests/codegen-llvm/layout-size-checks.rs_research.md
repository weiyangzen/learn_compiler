# Research: sources/rust/tests/codegen-llvm/layout-size-checks.rs

## Purpose

`sources/rust/tests/codegen-llvm/layout-size-checks.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `layout-size-checks` test. It is driven by compile flags `-Copt-level=3`; constraints `only-x86_64`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `type RGB48`, `fn layout_array_rgb48`, `fn layout_array_i32`. Imports: `use std::alloc::Layout`. Checked LLVM symbols include `layout_array_rgb48`, `layout_array_i32`. The test contains 12 FileCheck directives (CHECK-NOT: 6, CHECK: 4, CHECK-LABEL: 2).

## Control Flow

The harness compiles exported or internal functions such as `layout_array_rgb48`, `layout_array_i32`. Notable control-flow constructs or call sites include `unwrap`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 imports: `use std::alloc::Layout` allocation types from `alloc`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3`; `only-x86_64`. FileCheck validates 12 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NOT`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
