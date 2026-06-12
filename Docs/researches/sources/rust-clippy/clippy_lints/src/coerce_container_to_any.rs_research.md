# Research: sources/rust-clippy/clippy_lints/src/coerce_container_to_any.rs

## Purpose
This file implements `COERCE_CONTAINER_TO_ANY`, a nursery lint that detects references to containers being coerced to `&dyn Any` when dereferencing the container would expose an inner `dyn Any`.

## Important APIs and Data Structures
- `CoerceContainerToAny` is a stateless late lint pass.
- `check_expr` inspects pointer unsizing adjustments and deref chains.
- `is_ref_dyn_any` and `is_dyn_any` identify `&dyn Any` and dynamic trait objects containing the `Any` diagnostic item.
- The suggestion uses `sugg::make_unop` and `Sugg::hir` to construct `&*x`, `&**x`, or mutable equivalents.

## Control Flow
The pass first checks whether the expression's final adjustment is pointer unsizing to `&dyn Any`. It then requires the expression's own type to be a reference whose referent is not already `dyn Any`. It walks the referent's deref chain and requires the final deref target to be `dyn Any`. If so, it suggests adding enough dereferences before the borrow so the coercion applies to the inner dynamic value rather than the container.

## Dependencies
The file depends on rustc type adjustments (`Adjust::Pointer`, `PointerCoercion::Unsize`), dynamic trait predicates, `Ty`, and `TyCtxt`. It uses `clippy_utils` for diagnostics, suggestions, deref-chain analysis, and the `Any` symbol.

## Integration Points
This is a standalone `LateLintPass` declared with `declare_lint_pass!`. It emits `COERCE_CONTAINER_TO_ANY` diagnostics and integrates with rustc type checking through expression adjustments.

## Risks
The diagnostic is heuristic: a user may intentionally want `Any` for the container itself. The suggestion is marked `MaybeIncorrect` because adding dereferences can change semantics, borrowing, or mutability. It also depends on the deref chain ending exactly at a `dyn Any` trait object.

## Test and Build Signals
Tests should cover `Box<dyn Any>`, nested containers, already-correct `&dyn Any`, mutable references, custom deref containers, and cases where the final deref target is not `Any`. Build signals include changes to dynamic trait predicate representation and pointer coercion adjustment kinds.
