# Research: sources/rust/src/tools/clippy/clippy_lints/src/reference.rs

## Purpose
Implements `DEREF_ADDROF`, detecting immediate dereference of a just-created reference such as `*&x` or `*&mut x`.

## Important APIs/Data Structures
`ManuallyDropThroughUnion` classifies special `ManuallyDrop` through union cases. `is_manually_drop_through_union` and `is_reached_through_union` protect cases where removing `*&` would alter explicit dereference behavior.

## Control Flow
`check_expr` matches unary deref over address-of, skips expansions and arrays, verifies syntax contexts, builds a suggestion from the addrof target, handles `ManuallyDrop` union adjustments, preserves enclosing parentheses, and emits a replacement.

## Dependencies
Uses rustc HIR expression nodes, type adjustments, Clippy suggestions/snippets, `adjust_derefs_manually_drop`, and source-span checks.

## Integration Points
Registered as `DerefAddrOf`. It integrates with rustc adjustment data to avoid unsafe behavior around `ManuallyDrop` inside unions.

## Risks
Known limitation: multiple deref/addrof pairs are not fully normalized. Array const-promotion, union field access, macro contexts, and parentheses can all affect semantics or parsing.

## Test/Build Signals
Tests should cover `*&x`, `*&mut x`, nested pairs, arrays excluded for const promotion, union `ManuallyDrop`, parentheses, macro spans, and field/index chains.
