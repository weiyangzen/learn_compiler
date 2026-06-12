# Research: sources/rust/compiler/rustc_lint/src/precedence.rs

## Purpose

This file implements the `ambiguous_negative_literals` early lint. It warns on expressions like `-1i32.abs()` where method-call precedence means the method is called before unary negation, which can surprise readers.

## Important APIs and Data Structures

The lint is `AMBIGUOUS_NEGATIVE_LITERALS`, implemented by `Precedence`. It inspects AST `ExprKind::Unary(UnOp::Neg, ...)`, then walks nested `ExprKind::MethodCall` receivers. Diagnostics use `AmbiguousNegativeLiteralsDiag` with two multipart suggestions: one for calling the method on the negative literal, one for preserving current behavior explicitly.

## Control Flow

`check_expr` only processes unary negation expressions. It follows the operand through one or more method-call receivers, tracking whether at least one method call was seen. If the final receiver is an integer or float literal, it emits the lint over the whole expression. Suggestion spans insert parentheses around either the negative literal or the literal-plus-method-call operand.

## Dependencies

It depends on AST expression structures, token literal kinds, early lint context, and diagnostic payloads from `lints.rs`.

## Integration Points

The lint runs before lowering/type checking because the ambiguity is syntactic. `report_in_external_macro` allows reporting in external macro contexts according to the lint declaration.

## Risks

The lint intentionally handles method-call chains but not all possible precedence surprises. Span correctness for multipart suggestions is the main risk, especially around macro-generated code or unusual formatting.

## Test/Build Signals

Build validates AST API use. UI tests should cover integer and float literals, method chains, no-method unary negation, non-literal operands, macro contexts, and both suggested parenthesizations.
