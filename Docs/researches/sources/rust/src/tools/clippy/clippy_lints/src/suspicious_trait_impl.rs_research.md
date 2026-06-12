# Research: sources/rust/src/tools/clippy/clippy_lints/src/suspicious_trait_impl.rs

## Purpose

Implements `SUSPICIOUS_ARITHMETIC_IMPL` and `SUSPICIOUS_OP_ASSIGN_IMPL`, warning when an operator trait implementation uses a different arithmetic operator than the trait suggests.

## Important APIs/Data Structures

The pass uses Clippy operator trait tables `BINOP_TRAITS`, `OP_ASSIGN_TRAITS`, `binop_traits`, and `trait_ref_of_method`. `count_binops` traverses an implementation method body without descending into closures and counts binary, unary neg/not, and assignment operators.

## Control Flow

`check_expr` forwards binary and assignment operators to `check_expr_inner`. That helper maps the operator to its expected trait ids, finds the enclosing impl method and implemented trait, skips matching traits, verifies the implemented trait is an arithmetic/operator-assignment trait, and lints only when the containing method has exactly one relevant operator.

## Dependencies

Depends on HIR parent-item lookup, lang items for operator traits, trait resolution for methods, Clippy visitor utilities, and diagnostic helpers.

## Integration Points

Runs late because it needs trait references and lang items. It integrates with Rust operator overloading conventions and avoids noisy diagnostics for methods with multiple operations.

## Risks

Some valid implementations intentionally use a different operator, especially for domain-specific algebra. Counting only one operation reduces false positives but misses compact expressions with multiple suspicious operations.

## Test/Build Signals

Tests should include `Add` using `-`, `AddAssign` using `-=` or `-`, correct operators, multiple-operation bodies, closures inside impl methods, non-operator traits, and unary operator interactions.
