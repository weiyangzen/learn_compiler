# Research: sources/rust/library/coretests/tests/num/wrapping.rs

## Purpose
This file validates wrapping arithmetic for both `core::num::Wrapping<T>` operator traits and primitive integer `wrapping_*` methods.

## Important APIs/Data Structures
Macros `wrapping_operation!`, `wrapping_assignment!`, and `wrapping_test!` generate operator tests for all signed and unsigned primitive integer types. The file also calls primitive methods such as `wrapping_add`, `wrapping_sub`, `wrapping_mul`, `wrapping_div`, `wrapping_rem`, and `wrapping_neg`.

## Control Flow
Generated tests construct zero, one, min, and max `Wrapping<T>` values, then assert binary, unary, and assignment operations for owned and referenced operands. `wrapping_int_api` manually checks overflow and non-overflow cases across primitive widths with pointer-width cfg branches. `wrapping_const` checks division and remainder behavior in a const block.

## Dependencies
It depends on `core::num::Wrapping`, primitive integer constants, pointer-width cfgs, and the test harness.

## Integration Points
The file is included by `num/mod.rs` and complements the unsigned/signed macro tests by focusing on explicitly wrapping semantics rather than checked or default debug overflow behavior.

## Risks
Signed min divided or remaindered by `-1` is subtle and historically fragile. Pointer-width-specific `isize`/`usize` expectations can miss unsupported widths. Operator impls for references are also part of the contract.

## Test/Build Signals
Passing tests confirm wrapping behavior for all primitive widths, `Wrapping<T>` trait forwarding, and const evaluation of the subtle signed division/remainder cases.
