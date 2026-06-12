# Research: sources/rust-clippy/clippy_lints/src/reference.rs

## Purpose
This file implements `DEREF_ADDROF`, which detects immediate dereference of a reference, such as `*&x` or `*&mut x`, and suggests using the underlying expression directly.

## Important APIs/Data Structures
The pass is `DerefAddrOf`. `ManuallyDropThroughUnion` models whether the expression reaches `ManuallyDrop` through a union and whether the explicit dereference is the point where `DerefMut` applies. Helpers `is_manually_drop_through_union` and `is_reached_through_union` protect special unsafe-layout cases.

## Control Flow
`check_expr` looks for `ExprKind::Unary(UnOp::Deref, addr_of_expr)` whose target is `ExprKind::AddrOf`. It rejects expansions, array const-promotion cases, and context mismatches. It builds a suggestion from the addrof target, with extra deref handling for direct `ManuallyDrop`-through-union cases, then emits a replacement.

## Dependencies
It depends on Clippy suggestion helpers, source snippets, manual-drop deref adjustment utilities, rustc HIR expression/parent APIs, typeck adjustments, and union type checks.

## Integration Points
This is a standalone late expression lint. Its safety-sensitive integration is with rustc adjustment metadata for `ManuallyDrop` and union field access.

## Risks
Removing `*&` can affect const promotion for arrays and unsafe union/`ManuallyDrop` behavior. The lint explicitly avoids or adjusts these cases.

## Test/Build Signals
Tests should cover simple `*&`, mutable refs, nested pairs, parenthesized expressions, arrays, union fields with `ManuallyDrop`, macro spans, and suggestion applicability. Build risks include adjustment APIs and HIR expression shape changes.
