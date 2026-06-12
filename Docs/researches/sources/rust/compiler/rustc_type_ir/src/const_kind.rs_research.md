# Research: sources/rust/compiler/rustc_type_ir/src/const_kind.rs

## Purpose

`const_kind.rs` defines the type-system representation of constants, unevaluated constants, const inference variables, valtrees, and categories of anonymous constants.

## Important APIs and Data Structures

- `ConstKind<I>` variants cover params, inference vars, bound consts, placeholders, unevaluated const items, evaluated values, errors, and generic const expressions.
- `UnevaluatedConst<I>` stores an unevaluated const id plus generic args.
- `ConstVid` is the newtype index for const inference variables.
- `InferConst` distinguishes inference vars from freshened const vars.
- `ValTreeKind<I>` represents value equality as scalar leaves or aggregate branches.
- `AnonConstKind` categorizes generic const expression, min-const-generics, generic const args, repeat counts, and non-type-system anon consts.

## Control Flow

The module is mostly data definitions. `ConstKind` implements custom debug formatting for each variant. `UnevaluatedConst::new` constructs an unevaluated const. `InferConst` debug and stable hashing prevent hashing live inference variables while allowing fresh variables. `ValTreeKind` provides checked and optional conversions to leaf or branch representations.

## Dependencies

It depends on `Interner`, bound const and placeholder types from binder infrastructure, derive macros for type folding/visiting/lifting, optional stable hashing/serialization, and `rustc_index::newtype_index`.

## Integration Points

These definitions are used across const generics, trait solving, canonicalization, type equality, CTFE-to-type-system value conversion, and diagnostics involving const arguments.

## Risks

Const values in the type system require representation equality to match semantic equality; this is why valtrees are distinct from CTFE allocations. Hashing live const inference variables is prohibited. Some unevaluated non-anon const forms are documented as not fully working, so consumers must treat them carefully.

## Test and Build Signals

Signals include const generic inference tests, valtree equality tests, generic const expression tests, serialization/stable hashing builds under nightly, and absence of stable-hash panics for freshened rather than live inference consts.
