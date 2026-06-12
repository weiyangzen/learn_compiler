# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/relate/higher_ranked.rs

## Purpose

This file provides helper entry points for higher-ranked type relations. It instantiates bound regions, types, and consts from a `Binder` with placeholders in a newly created universe so the solver can reason about `for<...>` values without letting older inference variables name the new placeholders.

## Important APIs and Data Structures

- `InferCtxt::enter_forall_and_leak_universe` creates a new universe and replaces bound variables with `PlaceholderRegion`, `PlaceholderType`, and `PlaceholderConst`.
- `InferCtxt::enter_forall` wraps that operation and invokes a closure with the instantiated value.
- `FnMutDelegate` supplies replacement callbacks for regions, types, and consts.
- The replacement types are local next-solver `Region`, `Ty`, and `Const` constructors backed by `DbInterner`.

## Control Flow

If a binder has no bound variables, `enter_forall_and_leak_universe` returns the inner value directly. Otherwise it creates the next universe, builds a delegate mapping each bound variable kind to a placeholder in that universe, and calls `DbInterner::replace_bound_vars_uncached`. `enter_forall` then logs the instantiated value and passes it to the caller-provided closure.

## Dependencies

The file depends on `rustc_type_ir::TypeFoldable`, tracing instrumentation, local `InferCtxt`, the next-solver bound variable and placeholder types, and the interner's bound-variable replacement helper.

## Integration Points

Higher-ranked subtyping and equality use these helpers before relating instantiated forms. The new universe interacts with generalization and unification checks through `UniverseIndex::can_name`, ensuring inference variables created before the call cannot name the placeholders. Any relations performed in the closure can still emit obligations or constraints into the surrounding inference context.

## Risks

The file explicitly notes that placeholders created by `enter_forall` are not prevented from appearing after the closure exits. Region subtyping constraints and nested goals can therefore still mention these placeholders, so callers must rely on later leak checking or conservative handling elsewhere. Using `enter_forall_and_leak_universe` directly is riskier than `enter_forall` because it exposes the instantiated value without a scoped closure.

## Test and Build Signals

Signals include successful HRTB subtyping checks, correct placeholder universe creation for bound lifetimes/types/consts, and failures when older variables try to name newer placeholders. Tests involving `for<'a>` trait bounds, higher-ranked function pointers, and nested goals that produce outlives constraints are especially relevant.
