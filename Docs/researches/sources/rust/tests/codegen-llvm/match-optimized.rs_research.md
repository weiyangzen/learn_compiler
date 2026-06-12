# Research: sources/rust/tests/codegen-llvm/match-optimized.rs

## Purpose

`sources/rust/tests/codegen-llvm/match-optimized.rs` is a Rust `codegen-llvm` test for match lowering and optimizer behavior in LLVM IR. Local comments add context: For optimized code we produce a switch with an unreachable target as the `otherwise` so LLVM knows the possible values. Compare with `tests/codegen/match-unoptimized.rs`. It is driven by compile flags `-Cno-prepopulate-passes -Copt-level=3`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `enum E`, `fn exhaustive_match`, `enum E2`, `fn exhaustive_match_2`. Checked LLVM symbols include `exhaustive_match`, `exhaustive_match_2`. The test contains 24 FileCheck directives (CHECK-NEXT: 15, CHECK: 7, CHECK-LABEL: 2).

## Control Flow

The harness compiles exported or internal functions such as `exhaustive_match`, `exhaustive_match_2`. Notable control-flow constructs or call sites include `match`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Cno-prepopulate-passes -Copt-level=3

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -Cno-prepopulate-passes -Copt-level=3`. FileCheck validates 24 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
