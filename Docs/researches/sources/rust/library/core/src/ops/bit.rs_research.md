# Research: sources/rust/library/core/src/ops/bit.rs

## Purpose

`bit.rs` defines the overloadable bitwise and shift operator traits in `core::ops`, plus standard impls for primitive bool and integer types. It covers unary bitwise not, binary bitwise and/or/xor, shifts, and the corresponding assignment operators.

## Important APIs/Data Structures

- Unary operator: `Not` with associated `Output` and `not(self)`.
- Binary bit operators: `BitAnd<Rhs>`, `BitOr<Rhs>`, `BitXor<Rhs>` with `bitand`, `bitor`, and `bitxor`.
- Shift operators: `Shl<Rhs>` and `Shr<Rhs>` with `shl` and `shr`.
- Assignment operators: `BitAndAssign`, `BitOrAssign`, `BitXorAssign`, `ShlAssign`, and `ShrAssign`.
- Implementation macros: `not_impl`, `bitand_impl`, `bitor_impl`, `bitxor_impl`, `shl_impl_all`, `shr_impl_all`, and assignment equivalents.

## Control Flow

The file is mostly declarative. Each trait declares the operator method and output shape expected by operator desugaring. Macros then generate const-unstable impls for primitive types by delegating to the compiler built-in operator for that primitive. `Not`, bitwise binary operators, and bitwise assignment operators cover `bool`, signed integers, and unsigned integers. Shift operators cover every integer left-hand side with every signed and unsigned integer shift-count type.

Assignment impls mutate `self` in place by applying the corresponding non-assignment built-in operation. The never type implements `Not` by matching on the impossible value, preserving exhaustiveness for `!`.

## Dependencies

This file has no explicit `use` dependencies. Its real dependencies are compiler lang items for operator desugaring, primitive numeric and boolean built-ins, stability attributes, const trait infrastructure, and diagnostic `on_unimplemented` messages for failed operator trait resolution.

## Integration Points

`ops::mod.rs` reexports all public traits. Rust parser and type checking desugar `!`, `&`, `|`, `^`, `<<`, `>>`, `&=`, `|=`, `^=`, `<<=`, and `>>=` into these traits where overloading is allowed. Primitive arithmetic and codegen rely on the generated impls matching intrinsic operator semantics, while generic libraries use these traits as bounds for bitmask, flag, and integer-like abstractions.

## Risks

Generated impl coverage must stay complete and symmetric across integer widths and signedness. Shift operators are especially sensitive because the left operand and shift count can have different integer types; missing one pair changes generic code behavior. Const trait attributes must track compiler support, since these operators are used in const contexts. Diagnostics also matter because operator-trait failures are common user-facing errors.

## Test/Build Signals

Signals include UI tests for operator desugaring and diagnostics, const-eval tests for primitive bit operations, compile-pass tests for all primitive shift-count combinations, and generic trait-bound tests for custom bitwise operator impls. Build failures in lang-item collection or duplicate primitive impls would indicate broken integration with compiler operator lowering.
