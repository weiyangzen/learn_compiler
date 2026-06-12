# Research: sources/rust/compiler/rustc_next_trait_solver/src/normalize.rs

## Purpose

`normalize.rs` implements `NormalizationFolder`, a fallible folder that eagerly normalizes alias types and unevaluated constants while collecting ambiguous normalization goals. It handles aliases under binders by temporarily replacing escaping bound variables with placeholders.

## Important APIs and Data Structures

- `NormalizationFolder` stores an inference context, binder universe stack, stalled goals, and a caller-provided `normalize` callback.
- `NormalizationFolder::new()` constructs the folder and `stalled_goals()` returns accumulated ambiguous goals.
- `HasEscapingBoundVars` records whether the alias was under escaping binders.
- `MaxUniverse` visits normalized terms to detect inference variables created in universes not nameable by the previous context.

## Control Flow

The folder descends through binders while tracking optional universe entries. For a type or const with aliases, it first folds nested arguments, then normalizes the alias term itself. If the alias has escaping bound variables, `BoundVarReplacer` maps those variables to placeholders before normalization, and `PlaceholderReplacer` restores the placeholders after normalization.

`normalize_alias_term()` creates a fresh universe before invoking the callback. If normalization is ambiguous and the alias had escaping bound variables, it checks whether the normalized result contains new inference variables in an unnameable universe. If so, it leaves the original alias unchanged and does not collect the ambiguous goal; otherwise it records the stalled goal and returns the normalized term.

## Dependencies

The module depends on `rustc_type_ir` fallible folding, type visiting, universe tracking, alias and const forms, `InferCtxtLike`, and solver `Goal`/`NoSolution`. It depends on local `BoundVarReplacer` and `PlaceholderReplacer` from `placeholder.rs`.

## Integration Points

Normalization is used by solver evaluation contexts for structural normalization of types and consts before candidate assembly, alias relation, and param-env characterization. Stalled goals are propagated to the solver so ambiguous normalization can be retried or reported as ambiguity.

## Risks

Higher-ranked aliases are subtle. Returning a normalized ambiguous term that references temporary placeholders would leak invalid regions, so the max-universe guard is essential. Failing to normalize alias arguments first would diverge from eager normalization expectations. The folder assumes the callback returns a term of the right kind for the input alias.

## Test and Build Signals

Signals include tests for associated type and const normalization, higher-ranked alias normalization, ambiguous normalization under binders, stalled goal propagation, no placeholder leakage, and no recursion overflow in deeply nested aliases.
