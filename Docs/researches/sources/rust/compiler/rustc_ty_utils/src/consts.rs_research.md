# Research: sources/rust/compiler/rustc_ty_utils/src/consts.rs

## Purpose
This file builds abstract const representations from THIR for generic const expressions and reports unsupported generic constant forms.

## Important APIs/Data Structures
Provider `thir_abstract_const` returns an optional `EarlyBinder<Const>`. Helpers include `recurse_build`, `check_binop`, `check_unop`, `IsThirPolymorphic`, and diagnostic constructors from `errors.rs`.

## Control Flow
`thir_abstract_const` first checks the `generic_const_exprs` feature and limits processing to anonymous or inline consts. It loads the THIR body, detects whether expressions or patterns contain non-region parameters, and only builds an abstract const if polymorphic. `recurse_build` recursively converts supported THIR expressions into `ty::Const` expression nodes and emits targeted diagnostics for unsupported borrowing, arrays, blocks, pointers, loops, control flow, closures, inline asm, and other operations.

## Dependencies
The file depends on THIR visitors, MIR binop/unop enums, `ty::Expr`, literal-to-const conversion, feature gates, diagnostics in `crate::errors`, and `TyCtxt` query APIs.

## Integration Points
The provider feeds `AbstractConst::new` rather than being called directly. It supports const generics by giving the compiler a structural representation for polymorphic const expressions.

## Risks
The supported expression subset is intentionally narrow. Incorrectly accepting control flow or pointer operations could make generic const equality unsound or impossible to evaluate. Several unsafe binder and reborrow paths are still `todo!`, so new THIR variants can cause panics if routed here.

## Test/Build Signals
Signals include generic const expression UI tests, diagnostics for unsupported const forms, and THIR lowering changes that exercise new expression variants.
