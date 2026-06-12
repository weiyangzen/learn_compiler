# Research: sources/rust/compiler/rustc_next_trait_solver/src/placeholder.rs

## Purpose

`placeholder.rs` provides paired folders for converting escaping bound variables into placeholders and later converting those placeholders back into the original bound variables. This supports normalization and relation under binders.

## Important APIs and Data Structures

- `BoundVarReplacer` replaces bound regions, types, and consts at or above the current binder depth with placeholders in fresh universes.
- `BoundVarReplacer::replace_bound_vars()` returns the transformed value and maps from placeholders to original bound variables.
- `PlaceholderReplacer` performs the inverse replacement after normalization.
- `PlaceholderReplacer::replace_placeholders()` folds a value using the recorded maps and universe stack.
- The replacers track `current_index`, `universe_indices`, and separate region/type/const maps.

## Control Flow

`BoundVarReplacer` walks through binders by shifting the current de Bruijn index. When it sees an eligible bound variable, it lazily creates universes up to the binding level, records the placeholder-to-bound mapping, and emits a placeholder. It panics if the value contains a bound variable outside the caller-provided universe stack.

`PlaceholderReplacer` shallowly resolves inference variables before replacing placeholders. For placeholders present in the recorded maps, it finds the matching universe entry, reconstructs the correct de Bruijn index relative to the current binder depth, and emits the original bound variable. Unknown placeholders are left in place, with recursive folding when infer/placeholders remain.

## Dependencies

The module depends on `rustc_type_ir` folding, placeholder and bound-variable types, `InferCtxtLike` universe creation and shallow resolution, and `IndexMap` for stable placeholder maps. It uses `tracing::debug` for region replacement logging.

## Integration Points

`normalize.rs` uses these folders to normalize aliases containing escaping bound variables without leaking binder-local variables. Other solver code can use the same pattern when temporarily moving binder-bound values into placeholder universes.

## Risks

Incorrect de Bruijn arithmetic can restore variables at the wrong binder depth. Universe stack mismatches produce panics such as unexpected placeholder universe or bound vars outside `universe_indices`. Leaving mapped placeholders unreplaced can leak placeholders to callers; replacing unrelated placeholders would be unsound.

## Test and Build Signals

Signals include normalization tests under nested binders, placeholders restored to original bound vars, no unexpected placeholder-universe panics, correct behavior for regions/types/consts, and debug traces showing expected region replacement when tracing is enabled.
