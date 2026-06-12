# Research: sources/rust/compiler/rustc_mir_build/src/builder/expr/mod.rs

## Purpose

`mod.rs` documents and declares the MIR expression-building submodules. Its main role is architectural: it explains how callers should choose between lowering an expression as a value, place, constant, temporary, rvalue, statement, or destination assignment.

## Important APIs and Data Structures

- Publicly exposed submodules from this file are `as_constant`, `as_place`, and `category`.
- Internal submodules are `as_operand`, `as_rvalue`, `as_temp`, `into`, and `stmt`.
- The documented primary APIs are `expr_into_dest`, `as_operand`, `as_temp`, `as_rvalue`, `as_place`, and `as_constant`.
- The documented control abstraction is `Category::of`, implemented in `category.rs`.

## Control Flow

The module comments describe the fallback chain. `expr_into_dest` lowers into a specified destination and can fall back to `as_rvalue`. `as_rvalue` can fall back to `as_operand` and wrap it in `Rvalue::Use`. `as_operand` can lower constants directly or create a temp. `as_temp` creates a temporary and delegates to either place or destination lowering. `as_place` returns direct places when possible and creates temporaries for rvalue-like expressions.

The comments also identify the cycle between `into`, `as_temp`, and `as_place`; that cycle is safe only when each `ExprKind` is implemented in the category where `Category::of` says it belongs.

## Dependencies

This file depends on its sibling expression modules. It has no executable logic beyond module declarations, but it defines the conceptual dependency graph among the expression lowering files.

## Integration Points

The rest of `rustc_mir_build` imports these modules through `builder::expr`. The documentation here guides new lowering work by identifying the correct implementation file and fallback behavior for each kind of expression.

## Risks

The primary risk is documentation drift. If the fallback chain or category assignments change without updating this file, new expression lowering code can be placed in the wrong module, causing extra temporaries, bad drop behavior, or recursion. Module visibility also matters: only selected helpers are public to the crate, while most lowering details remain internal to the expression module.

## Test/Build Signals

Build signals are limited to module visibility and path errors. Behavioral signals are indirect: MIR-building tests that exercise the lowering cycle validate that the documented routes still match implementation. New expression kinds should be checked against this file and `category.rs` together.
