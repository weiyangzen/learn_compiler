# Research: sources/rust-clippy/clippy_lints/src/suspicious_trait_impl.rs

## Purpose
Implements `SUSPICIOUS_ARITHMETIC_IMPL` and `SUSPICIOUS_OP_ASSIGN_IMPL`. It detects implementations of arithmetic/operator-assignment traits that use a different arithmetic operator than the trait implies, such as subtraction inside `Add::add`.

## Important APIs/Data Structures
The pass is `SuspiciousImpl`. `check_expr_inner` maps a binary or assignment operator to its corresponding lang-item traits using `binop_traits`, then compares the containing impl's trait id. `count_binops` counts binary, unary not/negation, and assignment-op expressions in the method body.

## Control Flow
`check_expr` forwards every binary and assignment-op expression to `check_expr_inner`. The helper finds the parent impl item/method, retrieves the implemented trait, checks whether the expression's operator trait differs from the implemented arithmetic/op-assign trait, and only emits when the method body contains exactly one operator-like expression.

## Dependencies
The lint depends on Clippy operator trait tables, `trait_ref_of_method`, rustc lang items, HIR parent item lookup, and visitor traversal without closures.

## Integration Points
It plugs into the late lint framework so trait resolution is available. Separate lint IDs distinguish ordinary arithmetic traits from `OpAssign` traits while sharing the same implementation logic.

## Risks
The single-operator gate avoids many false positives but also misses multi-step wrong implementations. Some operator mismatches may be intentional for domain-specific algebra; those require local allow attributes.

## Test/Build Signals
No inline tests are present. UI tests should cover each arithmetic/operator-assignment trait family, matching operators, mismatched operators, multi-operator suppression, closures, and unary operator counting.
