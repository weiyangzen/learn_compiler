# Research: sources/rust/tests/codegen-llvm/issues/issue-122734-match-eq.rs

## Purpose

`sources/rust/tests/codegen-llvm/issues/issue-122734-match-eq.rs` is a Rust `codegen-llvm` test for a regression scenario for a previously reported rustc LLVM-codegen or optimization issue. Local comments add context: ! Tests that matching + eq on `Option<FieldlessEnum>` produces a simple compare with no branching It is driven by compile flags `-Copt-level=3 -Zmerge-functions=disabled`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `enum TwoNum`, `enum ThreeNum`, `fn match_two`, `fn match_three`, `fn match_two_ref`, `fn match_three_ref`. Checked LLVM symbols include `match_two`, `match_three`, `match_two_ref`, `match_three_ref`. The test contains 20 FileCheck directives (CHECK-NEXT: 16, CHECK-LABEL: 4).

## Control Flow

The harness compiles exported or internal functions such as `match_two`, `match_three`, `match_two_ref`, `match_three_ref`. Notable control-flow constructs or call sites include `match`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -Zmerge-functions=disabled

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. Its integration value is preventing regressions in the specific historical optimization/codegen scenario encoded by the file name and checks.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. As a regression test, simplifying the Rust source can accidentally stop covering the original failure mode.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3 -Zmerge-functions=disabled`. FileCheck validates 20 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
