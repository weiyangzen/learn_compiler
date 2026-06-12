# Research: sources/rust/library/core/src/num/saturating.rs

## Purpose

This file defines `Saturating<T>`, a transparent numeric wrapper whose standard arithmetic operators intentionally use saturating integer semantics. It lets users opt into saturating behavior at the type level instead of calling methods such as `saturating_add` manually at each operation.

The implementation covers formatting, arithmetic and bitwise traits, assignment variants, integer constants, common integer query/transformation methods, and signed/unsigned-specific helpers for all primitive integer types.

## Important APIs/Data Structures

- `pub struct Saturating<T>(pub T)`: stable transparent tuple wrapper with derives for equality, ordering, clone/copy, default, and hash.
- Formatting impls: `Debug`, `Display`, `Binary`, `Octal`, `LowerHex`, and `UpperHex` delegate directly to the wrapped value.
- `saturating_impl!`: implements operator traits for all primitive integers. Arithmetic `Add`, `Sub`, `Mul`, and `Div` use primitive saturating methods; `Rem` delegates to normal remainder; bitwise operators delegate to primitive bitwise operations.
- Assignment impls: `AddAssign`, `SubAssign`, `MulAssign`, `DivAssign`, `RemAssign`, `BitXorAssign`, `BitOrAssign`, and `BitAndAssign` exist for both `Saturating<T>` operands and raw primitive operands.
- `saturating_int_impl!`: adds associated constants `MIN`, `MAX`, `BITS`, and methods such as `count_ones`, `count_zeros`, `trailing_zeros`, rotations, byte/bit reversal, endian conversion, and `pow`.
- `saturating_int_impl_signed!`: adds signed-only `leading_zeros`, `abs`, `signum`, `is_positive`, `is_negative`, and `Neg`.
- `saturating_int_impl_unsigned!`: adds unsigned-only `leading_zeros` and `is_power_of_two`.

## Control Flow

The file starts with the public wrapper and simple formatter impls. It then contains commented-out shift operator prototypes documenting unresolved design questions for `Shl` and `Shr`; these do not affect current behavior.

The active implementation is macro-driven. `saturating_impl!` expands over `usize`, unsigned integers, `isize`, and signed integers to implement operator traits. Each operator body constructs a new `Saturating` from either a primitive saturating operation or an ordinary bitwise/remainder operation. Assignment operators reuse the corresponding binary operator by writing back to `*self`.

`saturating_int_impl!` then expands inherent methods over the same primitive list. Signed and unsigned method macros add the smaller API differences after the shared methods. All methods are thin wrappers around primitive integer methods, preserving the `Saturating` wrapper for value-producing operations.

## Dependencies

The file depends on `crate::fmt` and operator traits from `crate::ops`. It also relies on primitive integer inherent methods such as `saturating_add`, `saturating_sub`, `saturating_mul`, `saturating_div`, `saturating_pow`, `rotate_left`, `swap_bytes`, `reverse_bits`, and endian conversion methods.

Reference forwarding uses core macro helpers such as `forward_ref_binop!`, `forward_ref_op_assign!`, and `forward_ref_unop!`. Stability and constness are controlled with standard library attributes like `#[stable]`, `#[rustc_const_stable]`, and `#[rustc_const_unstable]`.

## Integration Points

`Saturating<T>` is exposed through `core::num`/`std::num` as the public wrapper for intentional saturating arithmetic. Its operator implementations integrate with Rust's standard operator traits, and its transparent layout and public field allow direct extraction or construction of the underlying primitive.

The wrapper integrates with the primitive integer API surface by mirroring many familiar methods and constants. It also participates in rustdoc through generated examples and in compiler diagnostics through `#[rustc_diagnostic_item = "Saturating"]`.

## Risks

Division and remainder still have panic cases for division by zero because saturating integer division does not remove that precondition. The doctests explicitly include a `should_panic` division-by-zero example.

The commented shift implementation shows unresolved semantics for saturating shift operators. Adding these later could be compatibility-sensitive because users may expect wrapping, saturating, or primitive-like shift behavior.

The macro expansion is broad and repetitive. A missed primitive list, mismatched stability attribute, or inconsistent signed/unsigned method can create API gaps. `Rem` and bitwise operators are not inherently saturating in the same sense as addition or multiplication, so documentation and user expectations need care.

## Test/Build Signals

The file provides many doctests for operator behavior, constants, bit operations, endian conversion, powers, signed absolute value, sign queries, and unsigned power-of-two checks. There are also stability and const-eval attributes on most implementations, which should be checked by the library build and stability tooling.

Useful validation includes core library tests for each primitive type, doctests for `std::num::Saturating`, const-eval tests for stable const methods and const operator feature gates, and explicit edge cases for min/max, signed `MIN`, zero divisors, and assignment with raw primitive operands.
