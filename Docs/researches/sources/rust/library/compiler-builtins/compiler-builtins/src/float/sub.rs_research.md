# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/float/sub.rs

## Purpose
This module implements soft-float subtraction intrinsics by delegating to addition with the second operand’s sign bit flipped.

## Important APIs/Data Structures
Exported symbols are `__subhf3`, `__subsf3`, `__subdf3`, and `__subtf3` with PowerPC alias `__subkf3`. It uses each float type’s `SIGN_MASK`.

## Control Flow
Each function constructs `-b` by XORing `b.to_bits()` with the sign mask and then calls the corresponding addition intrinsic. The f128 path conditionally imports either `__addkf3` or `__addtf3` depending on PowerPC target cfg.

## Dependencies
It depends on `crate::support::Float`, `crate::float::add`, and feature cfgs for f16/f128.

## Integration Points
Subtraction behavior is therefore tied directly to `float/add.rs`. `builtins-test/tests/addsub.rs` tests add and sub together.

## Risks
Delegation is compact but means any add bug becomes a subtract bug. Sign-bit toggling must preserve NaN payloads and rely on `add` for correct NaN/signed-zero semantics.

## Test/Build Signals
Exact representation add/sub fuzz tests cover these symbols under enabled types and target cfgs.
