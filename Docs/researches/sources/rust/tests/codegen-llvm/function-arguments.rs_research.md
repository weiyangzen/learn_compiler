# Research: sources/rust/tests/codegen-llvm/function-arguments.rs

## Purpose

`sources/rust/tests/codegen-llvm/function-arguments.rs` is a Rust `codegen-llvm` test for function argument ABI attributes, scalar validity ranges, pointer aliasing, and aggregate passing. It is driven by compile flags `-Copt-level=3 -C no-prepopulate-passes`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(rustc_attrs)`, `feature(allocator_api, unsafe_unpin)`. Declared items: `struct S`, `struct UnsafeInner`, `struct NotUnpin`, `enum MyBool`, `fn boolean`, `fn maybeuninit_boolean`, `fn enum_bool`, `fn maybeuninit_enum_bool`, `fn char`, `fn maybeuninit_char`, `fn int`, `fn nonzero_int`, `fn option_nonzero_int`, `fn readonly_borrow`, `fn readonly_borrow_ret`, `fn static_borrow`, `fn named_borrow`, `fn unsafe_borrow`, plus 35 more. Imports: `use std::marker::{PhantomPinned, UnsafeUnpin}`, `use std::mem::MaybeUninit`, `use std::num::NonZero`, `use std::ptr::NonNull`. Checked LLVM symbols include `boolean`, `maybeuninit_boolean`, `enum_bool`, `maybeuninit_enum_bool`, `char`, `maybeuninit_char`, `int`, `nonzero_int`, `option_nonzero_int`, `readonly_borrow`, `readonly_borrow_ret`, `static_borrow`, `named_borrow`, `unsafe_borrow`, plus 35 more. The test contains 59 FileCheck directives (CHECK: 49, CHECK-SAME: 10).

## Control Flow

The harness compiles exported or internal functions such as `boolean`, `maybeuninit_boolean`, `enum_bool`, `maybeuninit_enum_bool`, `char`, `maybeuninit_char`, `int`, `nonzero_int`, `option_nonzero_int`, `readonly_borrow`, plus 39 more. Notable control-flow constructs or call sites include `for`, `loop`, `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -C no-prepopulate-passes unstable feature gates: rustc_attrs, allocator_api, unsafe_unpin imports: `use std::marker::{PhantomPinned, UnsafeUnpin}`, `use std::mem::MaybeUninit`, `use std::num::NonZero`, `use std::ptr::NonNull` allocation types from `alloc`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=3 -C no-prepopulate-passes`. FileCheck validates 59 expected IR patterns; representative prefixes are `CHECK`, `CHECK-SAME`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
