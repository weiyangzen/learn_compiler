# Research: sources/rust/library/core/src/ops/arith.rs

## Purpose

This file defines the core arithmetic operator traits used by Rust's `+`, `-`, `*`, `/`, `%`, unary `-`, and assignment variants. These traits are language items, so they connect surface syntax to trait resolution. The file also provides the standard implementations for primitive integer and floating-point types, including forwarding implementations for references.

## Important APIs/Data Structures

- Binary operator traits:
  - `Add<Rhs = Self>` for `+`
  - `Sub<Rhs = Self>` for binary `-`
  - `Mul<Rhs = Self>` for `*`
  - `Div<Rhs = Self>` for `/`
  - `Rem<Rhs = Self>` for `%`
- Unary operator trait:
  - `Neg` for unary `-`
- Assignment operator traits:
  - `AddAssign<Rhs = Self>` for `+=`
  - `SubAssign<Rhs = Self>` for `-=`
  - `MulAssign<Rhs = Self>` for `*=`
  - `DivAssign<Rhs = Self>` for `/=`
  - `RemAssign<Rhs = Self>` for `%=`
- Each non-assignment trait has an associated `Output` type. Assignment traits mutate `self` and return `()`.
- Implementation macros: `add_impl!`, `sub_impl!`, `mul_impl!`, `div_impl_integer!`, `div_impl_float!`, `rem_impl_integer!`, `rem_impl_float!`, `neg_impl!`, and assignment equivalents.

## Control Flow

Each trait definition is followed by a macro that implements it for primitive numeric types. The primitive implementations are thin wrappers around the corresponding built-in operator:

- `Add`, `Sub`, and `Mul` return `self + other`, `self - other`, and `self * other`, inheriting overflow checks for numeric primitives.
- `Div` and `Rem` are split into integer and float macro paths so integer impls can document division-by-zero and signed overflow panic behavior while floats use IEEE-style primitive behavior.
- `Neg` is implemented only for signed integers and floats.
- Assignment impls perform the corresponding compound assignment directly on `*self`.
- `forward_ref_binop!`, `forward_ref_unop!`, and `forward_ref_op_assign!` generate implementations for referenced operands.

## Dependencies

- Rust compiler language-item attributes such as `#[lang = "add"]`, `#[lang = "sub"]`, and the other operator language items.
- Stability and const-trait attributes: most traits are stable since Rust 1.0 or 1.8, with `const_ops` marked unstable.
- Diagnostic attributes such as `#[rustc_on_unimplemented]` and `#[diagnostic::on_unimplemented]` provide tailored compiler errors for missing operator implementations.
- `#[rustc_inherit_overflow_checks]` on relevant primitive impl methods preserves debug/release overflow-check behavior for built-in arithmetic.
- Reference forwarding macros supply ergonomic operator use with borrowed operands.

## Integration Points

This file is the operator-trait bridge between syntax and library implementations. User-defined types implement these traits to participate in arithmetic syntax, and standard numeric wrappers such as `Wrapping<T>` import these traits to define their own operator semantics.

Compiler integration is direct:

- The `#[lang]` attributes identify the traits used by parser/type-checker lowering of arithmetic and assignment syntax.
- `#[rustc_diagnostic_item]` on methods such as `add`, `sub`, `mul`, `div`, `rem`, and `neg` gives diagnostics stable handles.
- Custom `on_unimplemented` messages improve errors for unsupported mixed integer/float arithmetic and missing operator impls.

## Risks

- Because these are language items, signature changes would break operator lowering and a very large part of the ecosystem.
- Primitive impls deliberately call the primitive operator inside the trait method. The `#[rustc_inherit_overflow_checks]` attribute is important for preserving ordinary overflow behavior.
- Integer division and remainder impls must preserve panic documentation and `#[track_caller]` behavior for division by zero and signed overflow.
- Assignment traits lack associated output types by design; changing them would be incompatible with compound-assignment syntax.
- Reference forwarding macros expand public trait impls. Removing or altering them would break common borrowed-operand expressions.
- New primitive numeric types must be added consistently across every relevant macro invocation, including floats, signed-only negation, and assignment impls.

## Test/Build Signals

- Doctests cover user-defined implementations of each trait and examples for primitive operations.
- Compiler tests should verify language-item wiring for all arithmetic syntax and assignment syntax.
- Primitive behavior should be checked for overflow inheritance, division-by-zero tracking, signed minimum division/remainder overflow, and floating-point division/remainder behavior.
- Diagnostics tests should cover missing operator implementations and mixed integer/float messages.
- Reference forwarding tests should cover value/reference combinations for binary, unary, and assignment operators.
