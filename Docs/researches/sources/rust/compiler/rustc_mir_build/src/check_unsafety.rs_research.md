# Research: sources/rust/compiler/rustc_mir_build/src/check_unsafety.rs

## Purpose

This file implements rustc's THIR-based unsafety checker. It walks a body, identifies operations that require unsafe context, emits hard errors or lints depending on the current safety context and lint levels, handles nested closures/inline const bodies owned by the same type-checking body, and emits `unused_unsafe` diagnostics after traversal.

## Important APIs/Data Structures

- `pub(crate) fn check_unsafety(tcx: TyCtxt<'_>, def: LocalDefId)`: query entry point registered by `lib.rs`.
- `UnsafetyVisitor<'a, 'tcx>`: THIR visitor with the compiler context, current HIR lint context, safety context, target features, assignment/union-pattern state, typing environment, queued warnings, and one-shot unsafe-block suggestion state.
- `SafetyContext`: `Safe`, `BuiltinUnsafeBlock`, `UnsafeFn`, or `UnsafeBlock { span, hir_id, used, nested_used_blocks }`.
- `UnsafeOpKind`: classifies operations that require unsafe, including unsafe function calls, inline assembly, unsafe fields, mutable/extern statics, raw pointer deref, union field access, layout-constrained field mutation/borrow, target-feature calls, unsafe binder casts, and explicit `Drop` calls.
- `UnusedUnsafeWarning` and `NestedUsedBlock`: defer warning emission until after traversal and support nested unsafe-block diagnostics.
- Main methods:
  - `in_safety_context`
  - `requires_unsafe`
  - `emit_deprecated_safe_fn_call`
  - `visit_inner_body`
  - `UnsafeOpKind::emit_unsafe_op_in_unsafe_fn_lint`
  - `UnsafeOpKind::emit_requires_unsafe_err`

## Control Flow

`check_unsafety` skips type-check child bodies and custom MIR, obtains and optionally steals THIR, determines the initial safety context from the HIR function signature, collects body target features, creates an `UnsafetyVisitor`, visits parameter patterns, visits the body root expression, sorts queued unused-unsafe warnings, and emits them as `UNUSED_UNSAFE` lints.

`UnsafetyVisitor::visit_block` switches safety context for compiler-generated unsafe blocks, user unsafe blocks, and safe blocks. `in_safety_context` restores the previous context and records unused or nested-used unsafe blocks when leaving an unsafe block.

`visit_pat` checks union destructuring, unsafe fields in struct/variant patterns, and layout-constrained field borrows/mutations. It tracks `inside_adt` and `in_union_destructure` so unsafe checks apply only to relevant pattern positions.

`visit_expr` first clears assignment information when leaving simple place-expression chains. It then handles safety-sensitive expression forms: scoped HIR-context changes, unsafe function calls, target-feature calls, explicit `Drop` calls, raw borrows of deref/union-field places, dereferences of mutable/extern statics and raw pointers, inline assembly and safe label blocks, ADT construction with unsafe fields, nested closures/const blocks, unsafe field and union field access, assignment to union fields, and unsafe binder casts. Unhandled expressions are walked normally.

`requires_unsafe` decides whether an operation is allowed, marks an unsafe block as used, suppresses compiler-generated unsafe blocks, honors `unsafe_op_in_unsafe_fn` lint allow levels, emits the deprecated-safe-2024 lint when applicable, or emits a hard error.

## Dependencies

- THIR expression/pattern/block visitor APIs and data structures from `rustc_middle::thir`.
- HIR safety, attributes, language items, binding modes, and lint context APIs.
- `rustc_session::lint::builtin` lints: `DEPRECATED_SAFE_2024`, `UNSAFE_OP_IN_UNSAFE_FN`, `UNUSED_UNSAFE`.
- Codegen target-feature metadata from `rustc_middle::middle::codegen_fn_attrs`.
- Diagnostic types from `crate::errors`.
- Type APIs for drop requirements, raw pointers, unions, ADTs, `Freeze`, target features, and function signatures.

## Integration Points

`lib.rs` registers this function as `providers.queries.check_unsafety`. It depends on THIR block safety annotations produced during THIR lowering, and it forces `mir_built(def)` before stealing THIR so other THIR-dependent queries run first. Diagnostics emitted here use the structs in `errors.rs`. The result influences compilation by producing E0133 errors and unsafe-related lints before MIR/codegen proceed.

## Risks

- Safety context inheritance is subtle: nested items, closure/const bodies, inline assembly label blocks, unsafe fns, and user unsafe blocks all have different rules.
- Lint-level HIR context must be kept in sync with `ExprKind::Scope`; otherwise unsafe lints can be emitted at the wrong level.
- Union access and assignment handling depends on `assignment_info` and place-expression traversal; regressions can incorrectly allow reads or reject writes.
- Target-feature checking must distinguish safe target-feature functions from unsafe calls and report build-enabled features accurately.
- THIR stealing assumes no later use by this query path; ordering with other THIR-dependent queries is guarded by `ensure_done().mir_built(def)`.

## Test/Build Signals

- UI tests for unsafe checking should cover unsafe calls in safe and unsafe fns, `unsafe_op_in_unsafe_fn`, unused/nested unsafe blocks, deprecated-safe-2024 functions, raw pointer deref, mutable and extern statics, inline assembly labels, target-feature calls, unsafe fields, union access/destructuring, unsafe binder casts, explicit `Drop::drop`, and closures/inline consts.
- Build signal: exhaustive matching over THIR expression and pattern variants will expose enum-shape changes.
- Diagnostic regression tests are important because much of this file selects between lint diagnostics and hard-error diagnostics based on context.
