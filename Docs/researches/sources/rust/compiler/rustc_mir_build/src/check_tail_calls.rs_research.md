# Research: sources/rust/compiler/rustc_mir_build/src/check_tail_calls.rs

## Purpose

This file implements the `check_tail_calls` query for validating explicit tail calls represented by THIR `ExprKind::Become`. It enforces language restrictions on `become`: it must be a direct function call, cannot be used in closures, must call a function definition or function pointer, and must satisfy ABI/signature constraints needed for guaranteed tail calls.

## Important APIs/Data Structures

- `pub(crate) fn check_tail_calls(tcx: TyCtxt<'_>, def: LocalDefId) -> Result<(), ErrorGuaranteed>`: query entry point.
- `TailCallCkVisitor<'a, 'tcx>`: THIR visitor carrying `TyCtxt`, THIR reference, typing environment, closure flag, caller def id, and accumulated error status.
- `check_tail_call(&mut self, call: &Expr<'_>, expr: &Expr<'_>)`: main validation routine for a `become` expression.
- Diagnostic helpers: `report_in_closure`, `report_builtin_op`, `report_op`, `report_non_call`, `report_calling_closure`, `report_calling_intrinsic`, `report_nonfn_callee`, `report_abi_mismatch`, `report_unsupported_abi`, `report_signature_mismatch`, `report_track_caller_caller`, `report_c_variadic_caller`, and `report_c_variadic_callee`.
- `op_trait_as_method_name`: maps operator lang items to method names for suggestions.

## Control Flow

The query obtains the THIR body, skips bodies with earlier type errors, records whether the body is a closure, and visits the root expression. During traversal, every `ExprKind::Become` delegates to `check_tail_call`.

`check_tail_call` rejects closure bodies first. It then extracts the caller function signature from `thir.body_type`, unwraps the THIR call expression from its expected scope node, rejects builtin operator-shaped expressions, and requires a `ExprKind::Call`. Non-HIR calls are treated as overloaded operators and get operator-specific diagnostics.

For callee validation, it handles closure trait call shims specially, rejects intrinsics, then requires either `FnDef` or `FnPtr`. It normalizes and erases regions for signature comparison, checks caller/callee ABI equality, checks whether the callee ABI supports guaranteed tail calls, compares input/output signatures, rejects `#[track_caller]` callers, and rejects C-variadic callers or callees. Diagnostics are accumulated in `found_errors` while the visitor still walks the body.

## Dependencies

- THIR visitor APIs from `rustc_middle::thir::visit`.
- THIR expression shapes: `Become`, `Scope`, `Call`, operator expressions.
- Type APIs from `rustc_middle::ty`, including `FnSig`, `FnDef`, `FnPtr`, normalization, region erasure, and closure detection.
- `rustc_abi::ExternAbi` for ABI checks.
- `rustc_hir::LangItem` and `DefKind` for operator/closure/intrinsic classification.
- `rustc_middle::middle::codegen_fn_attrs::CodegenFnAttrFlags` for `#[track_caller]`.
- `rustc_errors::Applicability` and diagnostic context for errors and suggestions.

## Integration Points

`lib.rs` registers this function as `providers.queries.check_tail_calls`. MIR building can rely on this query to reject unsupported explicit tail-call forms before lower-level MIR validation or codegen. The function also interacts with type checking assumptions: some invalid shapes are guarded with `span_bug!` because `hir_typeck` should already have rejected them.

## Risks

- Signature comparison currently has a FIXME for opaque return types; opaques can produce ICE-prone or under-specified behavior if not handled carefully.
- Closure calls in THIR appear through function trait call shims, so callee detection is subtle and easy to regress.
- Operator calls can be represented as function calls after desugaring; diagnostics must distinguish user call syntax from operator desugarings.
- `#[track_caller]` and C-variadic checks encode ABI-level restrictions; skipping them would allow tail calls that cannot be guaranteed.
- The query intentionally records the last emitted error in `found_errors`; broad changes to error accumulation could affect query result semantics.

## Test/Build Signals

- UI tests for explicit tail calls should cover valid calls, closure use, non-call operands, builtin and overloaded operators, closure callees, boxed/reference function callees, intrinsics, ABI mismatch, unsupported ABI, signature mismatch, `#[track_caller]`, and C variadic functions.
- Build signal: the visitor must compile against current THIR `ExprKind` and type API shapes.
- Runtime compiler signal: malformed accepted `become` expressions would likely surface later as MIR validation or codegen errors.
