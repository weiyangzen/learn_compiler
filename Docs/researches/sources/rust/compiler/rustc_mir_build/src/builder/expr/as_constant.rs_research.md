# Research: sources/rust/compiler/rustc_mir_build/src/builder/expr/as_constant.rs

## Purpose

`as_constant.rs` lowers THIR constant expressions into MIR `ConstOperand`s. It handles literals, ZST values, named constants, const parameters, const blocks, and static references, and contains the literal-to-MIR-constant conversion used by both normal MIR building and custom MIR parsing.

## Important APIs and Data Structures

- `Builder::as_constant` is the builder-facing entry point. It skips scope expressions and records canonical user type annotations for constants with user types.
- `as_constant_inner` is a reusable function that produces a `ConstOperand` without needing the full builder.
- `lit_to_mir_constant` maps `ast::LitKind` plus expected type to `Const`.
- Important types include `ConstOperand`, `Const`, `ConstValue`, `Scalar`, `CanonicalUserTypeAnnotation`, `UserTypeAnnotationIndex`, `LitToConstInput`, and `TyCtxt`.

## Control Flow

`as_constant` unwraps `ExprKind::Scope` recursively; every other expression is sent to `as_constant_inner` with a callback that records user type annotations. `as_constant_inner` switches on the THIR expression kind and constructs either immediate values, unevaluated constants, type-level constants, or pointers to statics.

Literal lowering first validates the expected type, normalizes pattern types to their base type, and then chooses the representation: byte allocations for strings, slices, C strings, and byte arrays; scalar integers, bools, chars, bytes, and floats; or error constants for erroneous literals. Integer literals are truncated to the primitive width of the destination type.

## Dependencies

This file depends on AST literal kinds, THIR expression kinds, MIR constants and interpreter values, type context APIs for allocation and lang-item checks, `parse_float_into_constval`, and `rustc_middle` helpers for errors and span bugs. Static references use `Scalar::from_pointer` and allocation IDs supplied by THIR.

## Integration Points

Expression lowering calls `as_constant` from `as_operand`, `as_rvalue`, and other value-producing paths. Custom MIR parsing calls `as_constant_inner` directly for literal operands and integer helper arguments. The canonical user type annotation side effect integrates constant lowering with MIR type-ascription metadata.

## Risks

`as_constant_inner` intentionally span-bugs on non-constant expression kinds; callers must classify expressions before using it. Literal conversion assumes type checking has established valid literal/type pairs, and uses `bug!` for impossible combinations. String and byte-string lowering allocates deduplicated CTFE data, so allocation salt and metadata handling must stay consistent with interpreter expectations.

## Test/Build Signals

Useful tests cover scalar literals, negative signed integers, truncation, floats, string and byte-string constants, C strings, const params, named type constants, const blocks, statics, ZST constants, and user type annotations. Build signals include compile errors when THIR constant variants or MIR `Const` representations change. Runtime validation should confirm constants evaluate correctly in MIR, CTFE, and codegen.
