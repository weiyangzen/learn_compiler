# Research: sources/rust/src/tools/clippy/clippy_lints/src/replace_box.rs

## Purpose
Implements `REPLACE_BOX`, detecting assignments that replace an existing `Box<T>` with `Default::default()` or `Box::new(value)`, causing an avoidable heap allocation.

## Important APIs/Data Structures
`ReplaceBox` caches consumed locals per body using `consumed_locals` and `loaded_bodies`. `MovedVariablesCtxt` implements `ExprUseVisitor` delegate callbacks. Helpers include `is_default_call`, `get_box_new_payload`, and `local_base`.

## Control Flow
`check_expr` looks for assignments to initialized `Box<T>` places, excludes moved locals/fields, then suggests assigning through `*lhs` either from `Default::default()` or the `Box::new` payload. `check_body_post` clears cached body analysis.

## Dependencies
Uses rustc HIR/typeck, expression-use visitor, boxed type extraction, default-equivalent detection, trait implementation checks, and Clippy suggestion utilities.

## Integration Points
The lint integrates with ownership analysis to avoid suggesting writes through moved locals. It relies on the `OwnedBox` lang item and `Default` diagnostic item.

## Risks
Moved local tracking is conservative and projection-sensitive. Unsized inner types, late initialization, macros, and field chains can make a deref assignment invalid or semantically different.

## Test/Build Signals
Tests should cover box assignment from default and `Box::new`, initialized versus late-initialized locals, moved locals/fields, unsized boxes, nested fields, default trait absence, macro spans, and body cache clearing.
