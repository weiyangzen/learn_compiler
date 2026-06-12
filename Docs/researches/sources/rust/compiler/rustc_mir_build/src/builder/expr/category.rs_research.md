# Research: sources/rust/compiler/rustc_mir_build/src/builder/expr/category.rs

## Purpose

`category.rs` classifies THIR expression kinds by their natural MIR lowering mode. This classification keeps the expression builder's fallback cycle finite by deciding whether an expression is best treated as a place, a constant, an rvalue lowered by `as_rvalue`, or a value-producing control-flow expression lowered by `into`.

## Important APIs and Data Structures

- `Category` has three cases: `Place`, `Constant`, and `Rvalue(RvalueFunc)`.
- `RvalueFunc` distinguishes `Into` from `AsRvalue`.
- `Category::of` maps each `ExprKind` to one category, except `ExprKind::Scope`, which has no category and must be unwrapped by callers.

## Control Flow

The function is a single match over `ExprKind`. Place-like forms include variables, fields, derefs, indexes, upvars, type ascriptions, unsafe-binder unwraps, and reborrows. Constants include literals, named constants, const params, const blocks, statics, ZST literals, and non-HIR literals. Branching or destination-sensitive forms such as blocks, matches, ifs, loops, calls, borrows, ADTs, yields, inline asm, breaks, returns, and logical ops are classified as `RvalueFunc::Into`. Arithmetic, casts, aggregates, repeats, closures, assignments, pointer coercions, thread-local refs, and unsafe-binder wrapping are classified as `RvalueFunc::AsRvalue`.

## Dependencies

This file depends only on THIR `ExprKind`, but it encodes assumptions about all other expression lowering modules: `into.rs`, `as_rvalue.rs`, `as_operand.rs`, `as_place.rs`, and `as_temp.rs`.

## Integration Points

`as_operand`, `as_rvalue`, `expr_into_dest`, and `as_place` consult this classification to choose direct lowering or fallback. It is effectively the routing table for `expr/mod.rs`'s documented lowering graph.

## Risks

Misclassifying an expression can cause infinite fallback recursion, unnecessary temporaries, missed control-flow handling, or debug assertions. New THIR expression kinds must be added here in the category matching the implementation site. `Scope` deliberately returns `None`, so callers must unwrap scopes before asking for a category.

## Test/Build Signals

Build signals are exhaustive-match failures when `ExprKind` changes. Runtime signals include MIR-building panics from debug assertions, stack overflows from fallback cycles, or incorrect MIR for newly categorized expression forms. Focused MIR tests should cover each new THIR expression category when added.
