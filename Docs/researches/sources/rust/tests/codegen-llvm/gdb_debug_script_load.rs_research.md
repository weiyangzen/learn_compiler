# Research: sources/rust/tests/codegen-llvm/gdb_debug_script_load.rs

## Purpose

`sources/rust/tests/codegen-llvm/gdb_debug_script_load.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `gdb_debug_script_load` test. Local comments add context: Needs rustc to generate `main` as that's where the magic load is inserted. IOW, we cannot write this test with `#![no_main]`. It is driven by compile flags `-g -C no-prepopulate-passes -Cpanic=abort`; constraints `ignore-windows`; `ignore-apple`; `ignore-wasm`; `ignore-emscripten`.

## Important APIs and Data Structures

Crate attributes: `feature(lang_items)`, `no_std`. Declared items: `fn panic_handler`, `fn rust_eh_personality`, `fn lang_start`, `fn main`. Checked LLVM symbols include `main`, `__rustc_debug_gdb_scripts_section__`. The test contains 2 FileCheck directives (CHECK-LABEL: 1, CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `panic_handler`, `rust_eh_personality`, `lang_start`, `main`. Notable control-flow constructs or call sites include `loop`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -g -C no-prepopulate-passes -Cpanic=abort unstable feature gates: lang_items

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It includes an entry-point path so host/runtime setup or whole-program instrumentation can be checked.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change.

## Test and Build Signals

Harness directives: `ignore-windows`; `ignore-apple`; `ignore-wasm`; `ignore-emscripten`; `compile-flags: -g -C no-prepopulate-passes -Cpanic=abort`. FileCheck validates 2 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
