# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/coerce.rs

## Purpose

This file implements type coercion for rust-analyzer's type inference. It decides whether one type can be coerced to another, records expression adjustments for successful coercions, computes least-upper-bound coercions for multi-branch expressions, and exposes a query-style `could_coerce()` helper for canonical type pairs.

Supported coercions include never-to-any, subtyping/LUB unification, reborrowing references, raw pointer coercions, mutable-to-const pointer changes, unsized coercions through `CoerceUnsized`/`Unsize`, function item to function pointer reification, safe-to-unsafe function pointer coercion, and non-capturing closure to function pointer coercion. The file also controls when coercions may create two-phase borrows and when `!` coercion is sound for place-like expressions.

## Important APIs and Data Structures

- `CoerceDelegate<'db>` abstracts access to an inference context, parameter environment, target features, diverging type tracking, and sized type-variable knowledge.
- `Coerce<D>` is the core engine. Its flags control LUB versus subtype mode, two-phase borrow allowance, never coercion allowance, and obligation cause.
- `CoerceResult<'db>` is an `InferResult` carrying generated `Adjustment`s and the target/coerced type.
- `InferenceCoercionDelegate` adapts `InferenceContext` to `CoerceDelegate`.
- `InferenceContext::coerce()` is the expression-facing API. It structurally resolves source/target types, runs `Coerce`, registers obligations, and writes expression adjustments.
- `InferenceContext::try_find_coercion_lub()` handles branch/common-type coercions and may retroactively write adjustments to earlier expressions.
- `CoerceMany` is the public helper for constructs with many candidate result expressions, such as match arms, return expressions, breaks, arrays, and if/else forms.
- `could_coerce()` and the private standalone `coerce()` instantiate canonical types in a post-analysis inference context and answer whether coercion is possible.
- `CoerceVisitor` walks solver proof trees to validate unsizing obligations and reject ambiguous or impossible `CoerceUnsized` paths.

## Control Flow

`Coerce::coerce()` first shallow-resolves both types. It handles `!` sources, unresolved inference-variable sources, and then tries unsized coercion inside a rollbackable snapshot. If unsizing fails, it dispatches based on the target type for raw pointers and references, and based on the source type for function items, function pointers, closures, or default unification.

Reference coercion in `coerce_borrowed_pointer()` checks mutability, runs autoderef from the source reference, constructs candidate target references using the appropriate region strategy, and unifies them with the desired reference type. On success it combines autoderef adjustments with a final autoref adjustment.

`coerce_unsized()` rejects impossible or unhelpful targets early, finds `Unsize` and `CoerceUnsized` lang items, handles reference/raw-pointer reborrows if needed, creates a fresh coercion target variable, appends a pointer unsize adjustment, registers a `CoerceUnsized` obligation, and asks the solver proof tree visitor whether the obligation path is acceptable.

Function and closure coercions are narrower: function items cannot be intrinsics or `rustc_force_inline`, target-feature-sensitive safe casts are rejected, safe function types can coerce to unsafe function pointers, and closures only coerce to function pointers when `is_capturing_closure()` says they have no upvars.

For common-type coercions, `try_find_coercion_lub()` first special-cases equal types, force-inline functions, and function/closure signature unification. Otherwise it attempts to coerce the new expression to the previous merged type, then previous expressions to the new type, writing adjustments to the affected expression sites. `CoerceMany` wraps this protocol and reports type mismatches while preserving a final error type after failure.

## Dependencies

The file uses HIR ids, callable ids, function signatures, trait ids, and attributes from `hir_def`; rustc type relation and solver primitives from `rustc_type_ir`; and rust-analyzer inference types including `InferenceContext`, `AllowTwoPhase`, `AutoBorrowMutability`, `ExprIsRead`, `Autoderef`, `Adjustment`, `Adjust`, `AutoBorrow`, `PointerCast`, `TargetFeatures`, and `ParamEnvAndCrate`.

It integrates deeply with `crate::next_solver`: `InferCtxt`, relation APIs (`eq`, `sup`, `lub`), obligations, `ObligationCtxt`, canonical instantiation, proof-tree inspection, trait refs, predicates, region/type/const folding, and typing modes. It also consults `upvars_mentioned()` to determine whether a closure captures anything before allowing closure-to-function-pointer coercion.

## Integration Points

- `InferenceContext::coerce()` writes `expr_adjustments`, which expression-use analysis and later type/lowering stages consume.
- `CoerceMany` is the interface for constructs that need a common result type and can revise earlier expression adjustments.
- `could_coerce()` provides a non-mutating, query-like coercion check for canonical type pairs outside a full expression inference context.
- `TargetFeatures` and function attributes guard coercions from function items to safe function pointers.
- `CoerceVisitor` connects coercion to the trait solver by inspecting `Unsize` and `CoerceUnsized` proof trees rather than blindly trusting a registered obligation.

## Risks

- Snapshot boundaries are important. Failed speculative coercions create inference variables and obligations; missing rollback would pollute inference.
- Reborrow region selection differs between subtype and LUB modes and has special cases for nested references. Changing this can cause spurious lifetime errors or missed coercions.
- `coerce_never` must stay disabled for place expressions that are not real reads. Enabling it too broadly would accept unsound never coercions.
- `try_find_coercion_lub()` can retroactively adjust previous expressions. Incorrect adjustment reuse can make earlier branch expressions appear to have the wrong type.
- Unsized coercion validation depends on proof-tree shape and solver certainty. Ambiguous goals, recursion limits, and sized inference variables all require conservative handling.
- The standalone canonical `coerce()` has a FIXME about fallback because it only owns `InferCtxt`, not `InferenceContext`; unresolved variables are folded back to bound variables or error placeholders.

## Test/Build Signals

There are no in-file tests. Build signals include successful compilation of all adjustment variants, solver obligations, and proof-tree visitor code. Behavioral validation should cover reference reborrows, `&mut T` to `&T`, raw pointer mutability coercions, never coercions in read and non-read positions, unsizing to slices and trait objects, function item reification restrictions, target-feature casts, non-capturing versus capturing closure casts, multi-arm LUB coercion, forced unit branches, and canonical `could_coerce()` checks. Failures usually surface as missing/incorrect `Adjustment`s, wrong common branch type, rejected valid function-pointer coercions, or accepted invalid unsizing obligations.
