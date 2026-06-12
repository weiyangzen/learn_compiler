# Research: sources/rust/tests/codegen-llvm/intrinsics/transmute-niched.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/transmute-niched.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. Local comments add context: OPT: %0 = sub i8 %x, 10 OPT: %1 = icmp ule i8 %0, 2 It is driven by revisions `OPT DBG`; constraints `only-64bit (so I don't need to worry about usize)`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`. Declared items: `enum SmallEnum`, `fn check_to_enum`, `fn check_from_enum`, `fn check_to_ordering`, `fn check_from_ordering`, `enum Minus100ToPlus100`, `fn check_enum_from_char`, `fn check_enum_to_char`, `fn check_swap_pair`, `fn check_bool_from_ordering`, `fn check_bool_to_ordering`, `fn check_nonnull_to_ptr`, `fn check_ptr_to_nonnull`, `enum FourOrEight`, `fn check_nonnull_to_four_or_eight`, `fn check_four_or_eight_to_nonnull`. Imports: `use std::mem::transmute`, `use std::num::NonZero`, `use std::ptr::NonNull`. Checked LLVM symbols include `check_to_enum`, `check_from_enum`, `check_to_ordering`, `check_from_ordering`, `check_enum_from_char`, `check_enum_to_char`, `check_swap_pair`, `check_bool_from_ordering`, `check_bool_to_ordering`, `check_nonnull_to_ptr`, `check_ptr_to_nonnull`, `check_nonnull_to_four_or_eight`, `check_four_or_eight_to_nonnull`. The test contains 85 FileCheck directives (CHECK-NOT: 52, CHECK: 18, CHECK-LABEL: 13, CHECK-NEXT: 2).

## Control Flow

The harness compiles exported or internal functions such as `check_to_enum`, `check_from_enum`, `check_to_ordering`, `check_from_ordering`, `check_enum_from_char`, `check_enum_to_char`, `check_swap_pair`, `check_bool_from_ordering`, `check_bool_to_ordering`, `check_nonnull_to_ptr`, plus 3 more. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments imports: `use std::mem::transmute`, `use std::num::NonZero`, `use std::ptr::NonNull`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `revisions: OPT DBG`; `[OPT] compile-flags: -C opt-level=3 -C no-prepopulate-passes`; `[DBG] compile-flags: -C opt-level=0 -C no-prepopulate-passes`; `only-64bit (so I don't need to worry about usize)`. FileCheck validates 85 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-NOT`, `CHECK`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
