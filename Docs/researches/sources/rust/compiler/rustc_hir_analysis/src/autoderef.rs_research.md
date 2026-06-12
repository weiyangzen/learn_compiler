# Research: sources/rust/compiler/rustc_hir_analysis/src/autoderef.rs

## Purpose
Implements the `Autoderef` iterator used by type checking and method resolution to repeatedly dereference a type through built-in pointer derefs and overloaded `Deref` or `Receiver` trait projections.

## Important APIs/Data Structures
- `AutoderefKind::{Builtin,Overloaded}` records each deref step kind.
- `AutoderefSnapshot` stores iteration state: start flag, recursion-limit flag, prior steps, current type, and accumulated obligations.
- `Autoderef` carries inference context, span, body ID, parameter environment, current state, and configuration flags.
- Public builder/configuration methods: `new`, `include_raw_pointers`, `use_receiver_trait`, and `silence_errors`.
- Query methods: `final_ty`, `step_count`, `into_obligations`, `current_obligations`, `steps`, `span`, and `reached_recursion_limit`.
- `report_autoderef_recursion_limit_error` emits the recursion-limit diagnostic and suggests a larger limit.

## Control Flow
`Iterator::next` first yields the base type at step 0. Later calls enforce `tcx.recursion_limit`, stop on unconstrained inference variables, attempt built-in deref, and then attempt overloaded deref. Overloaded deref locates either `Deref::Target` or `Receiver::Target`, checks that the trait obligation may hold, normalizes the projection, stores pending obligations, and advances the current type.

## Dependencies
Depends on `rustc_infer` for inference context and obligations, `rustc_middle::ty` for type operations, `rustc_trait_selection` for obligation evaluation/normalization, `rustc_hir::limit::Limit`, lang items for `Deref` and `Receiver`, and crate diagnostics in `crate::errors`.

## Integration Points
Method probing, auto-deref coercions, receiver adjustment, and trait selection consume this iterator and later register its obligations. Recursion-limit diagnostics use crate name and span information for user-facing errors.

## Risks
Autoderef sits on a hot and correctness-sensitive path. Returning `None` too eagerly changes method lookup; normalizing too aggressively can produce fulfillment mismatches. The opaque-type jank path intentionally supports hidden opaque types with `Deref` item bounds. Recursion-limit silence is configurable, so callers must inspect `reached_recursion_limit` when errors are suppressed.

## Test/Build Signals
Indirectly covered by method resolution, deref coercion, recursion-limit, opaque type, and receiver trait tests. Build signals include trait solver API compatibility and lang-item availability.
