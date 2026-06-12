# Research: sources/rust/tests/codegen-llvm/issues/issue-123712-str-to-lower-autovectorization.rs

## Purpose

`sources/rust/tests/codegen-llvm/issues/issue-123712-str-to-lower-autovectorization.rs` is a Rust `codegen-llvm` test for a regression scenario for a previously reported rustc LLVM-codegen or optimization issue. Local comments add context: Ensure that the ascii-prefix loop for `str::to_lowercase` and `str::to_uppercase` uses vector instructions. It is driven by compile flags `-C opt-level=3`; constraints `only-x86_64`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `no_std`, `feature(str_internals)`. Declared items: `fn lower_while_ascii`. Checked LLVM symbols include `lower_while_ascii`. The test contains 4 FileCheck directives (CHECK-NEXT: 2, CHECK-LABEL: 1, CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `lower_while_ascii`. Notable control-flow constructs or call sites include `for`, `loop`, `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C opt-level=3 unstable feature gates: str_internals allocation types from `alloc`/`std` SIMD/vector layout support

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. Its integration value is preventing regressions in the specific historical optimization/codegen scenario encoded by the file name and checks.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints. As a regression test, simplifying the Rust source can accidentally stop covering the original failure mode.

## Test and Build Signals

Harness directives: `only-x86_64`; `compile-flags: -C opt-level=3`. FileCheck validates 4 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
