# Research: sources/rust/src/tools/clippy/clippy_utils/src/qualify_min_const_fn.rs

## Purpose
This file implements Clippy's MSRV-aware approximation of "minimal const fn" qualification. It walks MIR bodies and rejects language features, type forms, operations, and calls that are not stable for const functions under a supplied `Msrv`.

## Important APIs/Data Structures
- `McfResult = Result<(), (Span, Cow<'static, str>)>` carries either success or a diagnostic span/message.
- `is_min_const_fn(cx, body, msrv)` is the main checker for an MIR `Body`.
- `check_ty`, `check_rvalue`, `check_statement`, `check_operand`, `check_place`, and `check_terminator` partition validation by MIR construct.
- `is_stable_const_fn(cx, def_id, msrv)` checks rustc constness plus stability attributes against Clippy's MSRV model.
- `is_ty_const_destruct` currently treats a type as const-destructible when it does not need drop in the const context.

## Control Flow
`is_min_const_fn` first checks all local declaration types and the function output type, then rejects non-`Sized` trait clauses before `const_fn_trait_bound`. It walks all non-cleanup basic blocks, validating terminators and statements.

Statements delegate to place/rvalue/operand checks. Rvalues reject thread locals, pointer-to-int casts, transmute, function pointer casts, most unsizing, and non-integral/non-bool/non-char binary or unary operations. Places reject unstable union field access and raw pointer dereference based on MSRV gates. Terminators allow ordinary control flow, validate drops, switch discriminants, assertions, and calls, and reject coroutines/yields and inline asm. Calls are accepted only when the callee resolves to a stable const fn for the active MSRV, with a special rejection for calling `transmute` from const fn.

## Dependencies
The checker depends on rustc MIR types, `TyCtxt`, const stability metadata, `Instance::try_resolve`, type/trait selection infrastructure, and `rustc_const_eval::check_consts::ConstCx`. It also depends on Clippy's `msrvs` module for feature-version gates.

## Integration Points
Lints that suggest or validate `const fn` use this module to decide whether a function body can be const under the configured MSRV. The public `is_stable_const_fn` helper can be reused independently by call-site checks that only need callee stability.

## Risks
The header notes this code was moved from rustc and may differ from current rustc const qualification; stale semantics are the main risk. MIR evolves, so new `Rvalue`, `StatementKind`, `TerminatorKind`, or cast variants need explicit handling. `is_ty_const_destruct` has an unused more precise implementation and currently reduces to `!needs_drop`, which can be conservative or diverge from future const destruct behavior. Generic instance resolution can fail in cases where host effect predicates might prove constness, producing false negatives.

## Test/Build Signals
There are no local unit tests. Build failures catch MIR enum exhaustiveness changes. Behavioral validation should come from Clippy UI tests around `missing_const_for_fn` and related lints across MSRV boundaries, especially mutable references, trait bounds, raw pointer deref, union fields, const-stable library calls, unstable const functions, and drop behavior.
