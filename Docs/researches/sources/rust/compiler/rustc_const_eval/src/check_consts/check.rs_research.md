# Research: sources/rust/compiler/rustc_const_eval/src/check_consts/check.rs

## Purpose
This file implements the MIR visitor that checks const, static, and const-fn bodies for operations that are illegal, unstable, or conditionally allowed in const contexts.

## Important APIs/data structures
`Checker<'mir, 'tcx>` owns the const-checking visitor state: `ConstCx`, cached `Qualifs`, current span, transient local cache, primary error, and secondary diagnostics. `Qualifs` lazily runs flow-sensitive analyses for `HasMutInterior`, `NeedsDrop`, and `NeedsNonConstDrop`. Important methods include `check_body`, `local_is_transient`, `place_may_escape`, `check_live_drop`, `check_op`, `check_op_spanned`, and `qualifs_in_return_place`. The visitor implements MIR hooks such as `visit_rvalue`, `visit_operand`, `visit_statement`, and `visit_terminator`.

## Control flow
`check_body` skips async/coroutine bodies and `RustcDoNotConstCheck`, then visits the MIR. During visitation, rvalues detect thread-local access, coroutine construction, escaping mutable or interior-mutable borrows, raw pointer casts/comparisons, and other forbidden forms. Terminators classify calls as indirect, non-const, conditionally const, c-variadic, unstable intrinsic, panic shape, inline asm, or coroutine-related operations. `check_op_spanned` turns a `NonConstOp` status into a feature-gate check, stability check, primary diagnostic, or delayed secondary diagnostic.

## Dependencies
Dependencies include MIR visitor/dataflow APIs, HIR const context and attributes, type layout/visitation, trait obligations/selection, const operation diagnostics from `ops.rs`, qualification analyses from `qualifs`, resolver `FlowSensitiveAnalysis`, and crate error types.

## Integration points
`mod.rs` creates `ConstCx`, and compiler passes call `Checker::check_body` for const contexts. `post_drop_elaboration.rs` uses `Checker` for precise live-drop checks after drop elaboration. `ops.rs` supplies diagnostic construction and feature status. MIR dataflow determines transient locals and qualifications.

## Risks
The checker must avoid duplicate diagnostics by separating primary and secondary errors. Flow-sensitive queries avoid opaque-type cycles by checking type shortcuts carefully. Feature-gated and const-stability behavior must match staged API rules. Cleanup blocks are skipped, so assumptions about drop elaboration and reachability matter.

## Test/build signals
Signals include UI tests for const fn restrictions, const trait calls, raw pointer casts/comparisons, mutable/interior borrow escaping, non-const calls, panic restrictions, intrinsics, inline asm, live drops, staged API const stability, and MIR dataflow regression tests.
