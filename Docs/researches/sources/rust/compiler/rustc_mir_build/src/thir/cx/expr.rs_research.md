# Research: sources/rust/compiler/rustc_mir_build/src/thir/cx/expr.rs

## Purpose
This file lowers typed HIR expressions into THIR expressions for one body through `ThirBuildCx`. It is the main expression-side bridge from `rustc_hir` plus `TypeckResults` into `rustc_middle::thir`, preserving spans, scopes, type information, user type annotations, adjustments, overloaded operations, closure captures, inline assembly operands, and special compiler desugarings such as loop-match and const-continue.

## Important APIs and Data Structures
`ThirBuildCx::mirror_expr` and `mirror_exprs` are the public entry points used by the THIR body builder. They wrap recursive lowering in `ensure_sufficient_stack`.

`mirror_expr_inner` lowers an expression without assuming it is final: it creates a region scope from the HIR id, calls `make_mirror_unadjusted`, applies type-checker adjustments, then wraps the result in `ExprKind::Scope`.

`apply_adjustment` translates `Adjustment` values into THIR nodes such as `PointerCoercion`, `NeverToAny`, `Deref`, `Borrow`, `RawBorrow`, `Adt` for `Pin`, and `Reborrow`. It is where automatic coercions become explicit THIR structure.

`make_mirror_unadjusted` contains the HIR expression kind dispatch. It constructs THIR `ExprKind` variants for calls, method calls, borrow forms, blocks, assignment, operators, literals, structs and variants, closures, paths, inline asm, offset-of, inline consts, loops, matches, casts, type ascriptions, unsafe binder casts, arrays, tuples, and yields.

Helper APIs include `mirror_expr_cast`, `method_callee`, `convert_arm`, `convert_path_expr`, `convert_var`, `overloaded_operator`, `overloaded_place`, `convert_captured_hir_place`, `capture_upvar`, `is_upvar`, `field_refs`, `bin_op`, `assign_op`, and the local `ToBorrowKind` trait.

Key THIR data structures used here are `Expr`, `ExprId`, `ExprKind`, `AdtExpr`, `FieldExpr`, `FruInfo`, `ClosureExpr`, `InlineAsmExpr`, `InlineAsmOperand`, `LoopMatchMatchData`, `LocalVarId`, and region `Scope`.

## Control Flow
Expression lowering starts at `mirror_expr`, descends through `mirror_expr_inner`, lowers the raw HIR expression with `make_mirror_unadjusted`, then iterates `typeck_results.expr_adjustments(hir_expr)` and wraps the expression for each adjustment. The final scoped expression is pushed into `thir.exprs`.

`make_mirror_unadjusted` handles high-level cases first. Method calls and overloaded `Fn*` calls are rewritten into explicit call expressions with a synthesized zero-sized callee. Tuple-like ADT constructors are converted from calls into `ExprKind::Adt`. Built-in operators become `Binary`, `LogicalOp`, `Unary`, or `AssignOp`, while overloaded operators become method calls. Overloaded deref and indexing become a call followed by an explicit deref through `overloaded_place`.

Path lowering branches on `Res`. Functions and constructor functions become `ZstLiteral`; constants become `NamedConst`; const params become `ConstParam`; unit variants become zero-field `Adt`; statics become a pointer expression wrapped in `Deref`; locals become `VarRef` or `UpvarRef`.

Closure lowering extracts the closure/coroutine identity and generic args from the expression type, lowers every captured place with `capture_upvar`, and lowers fake reads through `convert_captured_hir_place`.

Special cases are embedded in the main dispatch: `AddrOf(Pin)` constructs `Pin { __pointer: ... }`; `OffsetOf` expands to intrinsic calls plus additions; loop bodies tagged with `LoopMatch` are validated and lowered into `ExprKind::LoopMatch`; `Break` tagged as const-continue becomes `ExprKind::ConstContinue`; casts of enum unit variants are lowered through discriminant computations.

## Dependencies
This file depends heavily on `rustc_hir` expression shapes, `rustc_middle::ty` type data, `rustc_middle::ty::adjustment` adjustment records, `rustc_middle::thir` node definitions, MIR operator and borrow enums, region scopes, ADT layout indices, and compiler diagnostics from `crate::errors`.

It uses `TypeckResults` for expression types, adjusted types, qpath resolutions, method-call detection, type-dependent defs, node args, field indices, closure fake reads, user-provided types, FRU field types, offset-of data, and coercion-cast classification.

## Integration Points
`ThirBuildCx` is defined in `cx/mod.rs`; this file implements its expression lowering methods. Pattern lowering calls back into `mirror_expr` for guard patterns. Block lowering, in sibling `cx/block.rs`, supplies `mirror_block` used throughout this file.

The generated THIR is consumed by MIR construction, match checking, THIR printing, and later borrow checking. User type annotations are preserved through `ValueTypeAscription`, `PlaceTypeAscription`, and `CanonicalUserType` wrappers for downstream diagnostics and MIR user type handling.

Closure capture lowering integrates with capture analysis data from `tcx.closure_captures` and `typeck_results.closure_fake_reads`. Static and thread-local references integrate with allocation reservation and static pointer typing in `TyCtxt`.

## Risks
The largest risk is semantic drift between HIR type checking and THIR lowering. Many branches assume `TypeckResults` invariants and use `span_bug!` or `bug!` if those invariants fail.

Adjustment lowering is delicate because spans, temporary scopes, and place-vs-value distinctions affect diagnostics and borrow checking. Pin lowering, overloaded deref/index lowering, and enum discriminant casts are especially sensitive.

Loop-match and const-continue lowering validates very specific HIR shapes; changes to the desugaring attributes or HIR statement layout can produce fatal diagnostics or ICEs if not updated here.

Closure capture lowering deliberately ignores index and subslice projections because captures do not include them. Changing capture precision could require updating that logic.

## Test and Build Signals
Relevant signals are rustc UI tests around THIR/MIR lowering, method calls, overloaded operators, closures and captures, casts, statics, `offset_of`, inline asm, pin borrows, `custom_mir`, loop-match, const-continue, and unsafe binder casts.

Build failures will typically surface as enum exhaustiveness errors when `hir::ExprKind`, `ExprKind`, `Adjustment`, or projection enums gain variants. Runtime compiler test failures are likely to be diagnostics span changes, MIR shape changes, or ICEs from violated type-checking assumptions.
