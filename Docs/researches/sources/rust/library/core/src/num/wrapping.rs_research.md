# Research: sources/rust/library/core/src/num/wrapping.rs

## Purpose

This file defines `Wrapping<T>`, a transparent newtype that gives primitive integer arithmetic explicit modular semantics through ordinary operators. It lets users write `Wrapping(a) + Wrapping(b)` and get the same behavior as `a.wrapping_add(b)`, independent of debug overflow checks.

The file also forwards formatting traits and exposes selected inherent integer helpers on `Wrapping<integer>`, mostly by delegating to the wrapped primitive value and wrapping results back in `Wrapping`.

## Important APIs/Data Structures

- `pub struct Wrapping<T>(pub T)`: a `#[repr(transparent)]` tuple struct with the same layout and ABI as `T`; derives comparison, copy/clone, default, and hash traits.
- Formatting impls: `Debug`, `Display`, `Binary`, `Octal`, `LowerHex`, and `UpperHex` delegate directly to the inner value.
- Shift macros:
  - `sh_impl_unsigned!` implements `Shl`, `ShlAssign`, `Shr`, and `ShrAssign` for `Wrapping<$t>` by `usize`.
  - `sh_impl_signed!` exists but is not enabled by `sh_impl_all!`.
  - `sh_impl_all!` expands shift impls for all primitive integer types.
- `wrapping_impl!`: implements arithmetic, bitwise, assignment, and negation operators for `Wrapping<usize/u*/isize/i*>`.
- `wrapping_int_impl!`: adds unstable inherent constants and utility methods for all primitive integer wrappers.
- `wrapping_int_impl_signed!`: adds signed-only helpers such as `abs`, `signum`, `is_positive`, and `is_negative`.
- `wrapping_int_impl_unsigned!`: adds unsigned-only helpers such as `is_power_of_two` and unstable `next_power_of_two`.

## Control Flow

The file is almost entirely macro-driven:

- Operator impls consume `Wrapping<$t>` values, apply the corresponding primitive wrapping method or bitwise operation to `.0`, and return a new `Wrapping`.
- Assignment impls update `self` by reusing the non-assignment operator implementation, keeping semantics centralized.
- Additional assignment impls accept raw primitive RHS values for arithmetic and bitwise assignment, converting them into `Wrapping(other)`.
- Forwarding macros such as `forward_ref_binop!`, `forward_ref_unop!`, and `forward_ref_op_assign!` generate reference-friendly operator impls.
- Shift impls use `wrapping_shl` and `wrapping_shr`; unsigned RHS impls are active only for `usize`, while signed RHS support is present as a macro but commented out in the aggregate macro.
- Inherent integer methods forward directly to primitive methods. Methods returning numbers wrap the primitive result; predicate and count methods return primitive `bool` or `u32` values.

## Dependencies

- `crate::fmt` for formatting trait implementations.
- `crate::ops` arithmetic, bitwise, shift, and assignment traits.
- Primitive integer inherent methods from the generated unsigned and signed integer APIs, especially `wrapping_add`, `wrapping_sub`, `wrapping_mul`, `wrapping_div`, `wrapping_rem`, `wrapping_abs`, rotations, endian conversion, and bit operations.
- Forwarding macros for reference operator implementations.
- Stability and const-operation attributes, including `#[rustc_const_unstable(feature = "const_ops")]`.

## Integration Points

`Wrapping<T>` is exposed as a standard numeric wrapper and is marked with `#[rustc_diagnostic_item = "Wrapping"]`, making it visible to compiler diagnostics. Its operator implementations depend on the operator traits defined in `core::ops`, and its behavior depends on primitive integer APIs generated elsewhere in `core::num`.

Because `Wrapping<T>` is `#[repr(transparent)]`, it is also an ABI and layout integration point: code can rely on `Wrapping<T>` having the same layout as `T`. The public tuple field `.0` is the intended escape hatch back to the primitive value.

## Risks

- Only `usize` shift RHS impls are currently enabled by `sh_impl_all!`; the macros contain commented-out support for other integer RHS widths. Accidentally enabling them would expand the public operator surface.
- Division and remainder are called `wrapping_*`, but primitive unsigned and most signed division semantics can still panic on zero, and signed minimum divided by `-1` remains a special primitive concern.
- Raw primitive RHS assignment exists for assignment operators but not for all binary operator forms, matching an explicit FIXME. Changing that asymmetry can affect type inference and trait coherence.
- `Wrapping<T>` formatting intentionally hides the wrapper and formats only the inner value; changing this would be a visible output compatibility break.
- Some inherent methods are unstable and feature-gated, while `reverse_bits` is stable. Stability attributes must remain aligned with the generated API surface.
- Const trait implementations are gated by `const_ops`; edits can affect compile-time operator use even when runtime behavior is unchanged.

## Test/Build Signals

- Doctests in the type and method documentation exercise basic wrapping subtraction, formatting-visible examples, bit manipulation, endian conversion, and unstable inherent helpers.
- Build validation should confirm all macro expansions for signed and unsigned primitive integer wrappers compile and do not conflict with forwarded reference impls.
- Operator tests should cover wrapping overflow, underflow, bitwise ops, assignment ops with both `Wrapping<T>` and raw primitive RHS values, shift counts greater than the bit width, and negation of unsigned and signed minimum values.
- ABI/layout expectations should be protected by tests or compiler checks around `#[repr(transparent)]`.
- Feature-gated APIs require nightly/unstable test coverage where enabled, especially `wrapping_int_impl` and `wrapping_next_power_of_two`.
