# Research: sources/rust/tests/codegen-llvm/intrinsics/select_unpredictable.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/select_unpredictable.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. Local comments add context: ZSTs should not need a `select` expression. It is driven by compile flags `-Copt-level=3 -Zmerge-functions=disabled`.

## Important APIs and Data Structures

Crate attributes: `feature(core_intrinsics)`, `crate_type = "lib"`. Declared items: `fn test_int`, `fn test_pair`, `struct Large`, `fn test_struct`, `fn test_zst`, `fn test_int2`, `fn test_pair2`, `fn test_struct2`, `fn test_zst2`. Checked LLVM symbols include `test_int`, `test_pair`, `test_struct`, `test_zst`, `test_int2`, `test_pair2`, `test_struct2`, `test_zst2`. The test contains 18 FileCheck directives (CHECK-LABEL: 8, CHECK: 6, CHECK-NEXT: 4).

## Control Flow

The harness compiles exported or internal functions such as `test_int`, `test_pair`, `test_struct`, `test_zst`, `test_int2`, `test_pair2`, `test_struct2`, `test_zst2`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -Zmerge-functions=disabled unstable feature gates: core_intrinsics compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3 -Zmerge-functions=disabled`. FileCheck validates 18 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
