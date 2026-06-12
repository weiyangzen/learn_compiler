# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/relate/generalize.rs

## Purpose

This file implements generalization used when instantiating type and const inference variables. It prevents cyclic inference values, enforces universe visibility, replaces unconstrained parts with fresh variables according to variance, and emits follow-up predicates when generalized aliases or bivariant parameters need extra constraints.

## Important APIs and Data Structures

- `InferCtxt::instantiate_ty_var` generalizes a source type, assigns it to the target type variable, registers well-formedness or alias-relate obligations when needed, and relates the generalized value back to the source.
- `InferCtxt::instantiate_const_var` performs the analogous operation for const inference variables with invariant variance.
- `InferCtxt::generalize` constructs a `Generalizer` for a target `TermVid`, determines the target universe/root, and returns a `Generalization<T>`.
- `Generalizer<'_, 'db>` implements `TypeRelation<DbInterner<'db>>` to fold a term against itself while replacing regions, types, consts, and aliases as required.
- `Generalization<T>` carries `value_may_be_infer` plus `has_unconstrained_ty_var` for later WF obligation emission.

## Control Flow

Instantiation first asserts the target variable is unknown, then calls `generalize` with the current relation's span, alias mode, variance, and source term. The resulting generalized term is either equated with another ty var or stored as a known value in the relevant unification table. If bivariant generalization introduced an unconstrained type variable, type instantiation registers `WellFormed(generalized_ty)`.

Generalization recursively relates a value to itself. For type variables it checks whether the variable is the same root as the target, which is an occurs-check error. Known variables are recursively generalized through their known value. Unknown variables may be reused if invariant and nameable by the target universe; otherwise they are replaced with fresh variables in the target universe. Regions are reused only in invariant/nameable cases; otherwise fresh region vars are created. Const vars follow the same root-cycle and universe rules. Alias types are either structurally related or replaced with a fresh inference variable when structural alias relation is disabled and doing so is complete enough.

## Dependencies

The file depends on `rustc_type_ir` relation traits, variance, infer variable IDs, type errors, alias relation directions, and visitability traits. It uses local `InferCtxt`, `TypeVariableValue`, `ConstVariableValue`, `MaxUniverse`, next-solver term/type/const/alias structures, and the `PredicateEmittingRelation` abstraction from `relate`.

## Integration Points

The core type relation code calls `instantiate_ty_var` and `instantiate_const_var` when a relation encounters an unconstrained inference variable. It registers obligations through the active relation, so callers such as subtyping, equality, and lattice operations receive alias-relate and well-formedness predicates in their normal obligation streams. It also interacts directly with inference storage and snapshot undo logs by creating or equating variables through `InferCtxtInner`.

## Risks

Occurs-check handling for aliases is deliberately incomplete in several cases, especially aliases with escaping bound vars or non-nameable inference variables. Pulling variables down to an older universe inside aliases can reject some programs that normalization might otherwise make valid. Bivariant parameters require WF obligations; forgetting those can leave generalized variables unconstrained. The relation intentionally misuses `TypeRelation` by relating equal inputs, so future changes to `Relate` behavior must preserve that assumption.

## Test and Build Signals

Useful signals include tests for cyclic type and const inference, associated-type cycles such as `<?0 as Trait>::Assoc == ?0`, generic const expression occurs checks, variance-sensitive subtyping, placeholder universe failures, and bivariant generic parameters requiring WF. Build warnings around `warn!("may incompletely handle alias type")` identify paths where current behavior is intentionally conservative.
