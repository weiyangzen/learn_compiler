# Research: sources/rust/tests/codegen-llvm/min-function-alignment.rs

## Purpose

`sources/rust/tests/codegen-llvm/min-function-alignment.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `min-function-alignment` test. Local comments add context: Functions without explicit alignment use the global minimum. NOTE: this function deliberately has zero (0) attributes! That is to make sure that It is driven by compile flags `-C no-prepopulate-passes -Z mir-opt-level=0 -Clink-dead-code`; revisions `align16 align1024`; constraints `ignore-wasm32 aligning functions is not currently supported on wasm (#143368)`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(rustc_attrs)`, `feature(fn_align)`. Declared items: `fn no_explicit_align`, `fn lower_align`, `fn higher_align`, `fn no_explicit_align_cold`. Checked LLVM symbols include `lower_align`, `higher_align`, `no_explicit_align_cold`. The test contains 5 FileCheck directives (CHECK-LABEL: 4, NOTE: 1).

## Control Flow

The harness compiles exported or internal functions such as `no_explicit_align`, `lower_align`, `higher_align`, `no_explicit_align_cold`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C no-prepopulate-passes -Z mir-opt-level=0 -Clink-dead-code unstable feature gates: rustc_attrs, fn_align

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `revisions: align16 align1024`; `compile-flags: -C no-prepopulate-passes -Z mir-opt-level=0 -Clink-dead-code`; `[align16] compile-flags: -Zmin-function-alignment=16`; `[align1024] compile-flags: -Zmin-function-alignment=1024`; `ignore-wasm32 aligning functions is not currently supported on wasm (#143368)`. FileCheck validates 5 expected IR patterns; representative prefixes are `NOTE`, `CHECK-LABEL`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
