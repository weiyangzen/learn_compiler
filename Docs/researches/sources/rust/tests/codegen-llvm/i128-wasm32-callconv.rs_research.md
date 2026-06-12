# Research: sources/rust/tests/codegen-llvm/i128-wasm32-callconv.rs

## Purpose

`sources/rust/tests/codegen-llvm/i128-wasm32-callconv.rs` is a Rust `codegen-llvm` test for 128-bit integer ABI alignment and call-convention lowering. Local comments add context: ! Verify that Rust implements the expected calling convention for `i128`/`u128`. an i128 is passed via registers It is driven by compile flags `-Copt-level=3 --target wasm32-wasip1`; constraints `needs-llvm-components: webassembly`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `no_std`, `no_core`, `feature(no_core, lang_items)`. Declared items: `fn extern_call`, `fn extern_ret`, `fn pass`, `fn ret`, `fn forward`. Checked LLVM symbols include `pass`, `extern_call`, `ret`, `forward`, `extern_ret`. The test contains 12 FileCheck directives (CHECK: 5, CHECK-LABEL: 3, CHECK-SAME: 3, CHECK-NEXT: 1).

## Control Flow

The harness compiles exported or internal functions such as `extern_call`, `extern_ret`, `pass`, `ret`, `forward`. Notable control-flow constructs or call sites include `for`, `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 --target wasm32-wasip1 unstable feature gates: no_core, lang_items

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `add-minicore`; `compile-flags: -Copt-level=3 --target wasm32-wasip1`; `needs-llvm-components: webassembly`. FileCheck validates 12 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-SAME`, `CHECK`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
