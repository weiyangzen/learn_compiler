# Research: sources/rust/tests/codegen-llvm/issues/issue-108395-branchy-bool-match.rs

## Purpose

`sources/rust/tests/codegen-llvm/issues/issue-108395-branchy-bool-match.rs` is a Rust `codegen-llvm` test for a regression scenario for a previously reported rustc LLVM-codegen or optimization issue. Local comments add context: ! Test for <https://github.com/rust-lang/rust/issues/108395>. Check that ! matching on two bools with wildcards does not produce branches. It is driven by compile flags `-Copt-level=3 -Zmerge-functions=disabled`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `fn wildcard`, `fn exhaustive`. Checked LLVM symbols include `wildcard`, `exhaustive`. The test contains 4 FileCheck directives (CHECK-LABEL: 2, CHECK-NOT: 2).

## Control Flow

The harness compiles exported or internal functions such as `wildcard`, `exhaustive`. Notable control-flow constructs or call sites include `for`, `match`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -Zmerge-functions=disabled

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. Its integration value is preventing regressions in the specific historical optimization/codegen scenario encoded by the file name and checks.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. As a regression test, simplifying the Rust source can accidentally stop covering the original failure mode.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3 -Zmerge-functions=disabled`. FileCheck validates 4 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NOT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
