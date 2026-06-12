# Research: sources/rust/tests/codegen-llvm/inline-always-works-always.rs

## Purpose

`sources/rust/tests/codegen-llvm/inline-always-works-always.rs` is a Rust `codegen-llvm` test for inlining decisions, inline attributes, and debug-info preservation. Local comments add context: SIZE-OPT: ret i32 8 SPEED-OPT: ret i32 8 It is driven by revisions `NO-OPT SIZE-OPT SPEED-OPT`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "rlib"`. Declared items: `fn callee`, `fn caller`. The test contains 1 FileCheck directives (CHECK-LABEL: 1).

## Control Flow

The harness compiles exported or internal functions such as `callee`, `caller`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `revisions: NO-OPT SIZE-OPT SPEED-OPT`; `[NO-OPT] compile-flags: -Copt-level=0`; `[SIZE-OPT] compile-flags: -Copt-level=s`; `[SPEED-OPT] compile-flags: -Copt-level=3`. FileCheck validates 1 expected IR patterns; representative prefixes are `CHECK-LABEL`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
