# Research: sources/rust/tests/codegen-llvm/link_section.rs

## Purpose

`sources/rust/tests/codegen-llvm/link_section.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `link_section` test. It is driven by compile flags `-C no-prepopulate-passes`; constraints `ignore-wasm32 custom sections work differently on wasm`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `static VAR1`, `enum E`, `static VAR2`, `static VAR3`, `fn fn1`. Checked LLVM symbols include `VAR1`, `VAR2`, `VAR3`, `fn1`. The test contains 4 FileCheck directives (CHECK: 4).

## Control Flow

The harness compiles exported or internal functions such as `fn1`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C no-prepopulate-passes

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `ignore-wasm32 custom sections work differently on wasm`; `compile-flags: -C no-prepopulate-passes`. FileCheck validates 4 expected IR patterns; representative prefixes are `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
