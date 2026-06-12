# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/at.rs

## Purpose
This file defines the `InferCtxt::at` interface: a cause- and parameter-environment-scoped API for relating values, normalizing them, and producing obligations. It is the ergonomic layer used by inference code for subtype, supertype, equality, and lattice operations.

## Important APIs and Data Structures
- `At` stores an `InferCtxt`, `ObligationCause`, and `ParamEnv`.
- `InferCtxt::at` creates an `At` context.
- `InferCtxt::fork` and `fork_with_typing_mode` clone inference state for branch-style checks.
- `At::sub`, `sup`, `eq`, `relate`, `lub`, and `deeply_normalize` expose common inference operations.
- `ToTrace` converts related values into `TypeTrace` diagnostics.

## Control Flow
`sub`, `sup`, and `eq` call `RelateExt::relate` with covariant, contravariant, or invariant variance. Returned solver goals are converted into `Obligation`s by preserving each goal's parameter environment and predicate while attaching the current cause. `lub` constructs a `LatticeOp`, relates the values, and returns both the result and obligations. `ToTrace` impls choose the diagnostic value-pair variant based on the related value type.

## Dependencies
The file depends on `rustc_type_ir` relation traits and variance, local next-solver types such as `Ty`, `Const`, `Region`, `TraitRef`, aliases, binders, and predicates, plus inference `relate::lattice`, obligation traits, and `NextSolverError`.

## Integration Points
This is a major integration point between type checking code and the relation engine. Canonical query result instantiation, opaque type equality, coercion fallback, and many diagnostics use `at(...).eq/sub/sup`.

## Risks
Variance direction is subtle: `sup(expected, actual)` relates using contravariance and flips subtype meaning for diagnostics. `GenericArg::to_trace` panics when relating different argument kinds. `fork_with_typing_mode` invalidates solver-cache assumptions by changing typing mode while cloning inference state, so callers must use it only for intended branch checks.

## Test and Build Signals
Signals include subtype/equality obligation generation, LUB results, diagnostics with expected/found values, generic-argument relation panics, and behavior of negative/coherence checks using forked typing modes.
