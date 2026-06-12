# Research: sources/rust/tests/codegen-llvm/match-optimizes-away.rs

## Purpose

`sources/rust/tests/codegen-llvm/match-optimizes-away.rs` is a Rust `codegen-llvm` test for match lowering and optimizer behavior in LLVM IR. It is driven by compile flags `-Copt-level=3 -Zmerge-functions=disabled`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `enum Three`, `enum Four`, `fn three_valued`, `fn four_valued`. Checked LLVM symbols include `three_valued`, `four_valued`. The test contains 6 FileCheck directives (CHECK-NEXT: 4, CHECK-LABEL: 2).

## Control Flow

The harness compiles exported or internal functions such as `three_valued`, `four_valued`. Notable control-flow constructs or call sites include `match`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -Zmerge-functions=disabled

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3 -Zmerge-functions=disabled`. FileCheck validates 6 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
