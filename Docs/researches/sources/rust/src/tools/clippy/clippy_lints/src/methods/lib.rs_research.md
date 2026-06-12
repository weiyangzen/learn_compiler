# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/lib.rs

## Purpose
Defines `SelfKind`, a small shared helper enum used to describe and match how a method's first argument relates to the parent type: by value, by shared reference, by mutable reference, or not as `self`.

## Important APIs/Data Structures
`SelfKind` has variants `Value`, `Ref`, `RefMut`, and `No`. `matches(cx, parent_ty, ty)` performs semantic type matching, and `description()` returns a diagnostic string.

## Control Flow
`matches` delegates to local helpers. `matches_value` accepts exact parent type, boxed parent type, or `Rc`/`Arc` containing the parent type. `matches_ref` accepts actual references with matching mutability or types implementing `AsRef<Parent>`/`AsMut<Parent>`. `matches_none` negates all self-like forms. The enum variant selects the relevant helper, with `Ref` also accepting copy-by-value parent types.

## Dependencies
Uses Clippy symbols and type utilities, especially `implements_trait` and `is_copy`. Rustc type APIs provide `Ty`, `Mutability`, ADT inspection, boxed type extraction, and diagnostic item lookup.

## Integration Points
This helper is shared by method-related lint infrastructure that needs to classify method receiver shapes for diagnostics or matching.

## Risks
Trait-based matching for `AsRef` and `AsMut` can be broader than syntactic references, so callers must use the classification in contexts where semantic receiver compatibility is intended.

## Test/Build Signals
Coverage should include exact self, `Box<T>`, `Rc<T>`, `Arc<T>`, references, mutable references, `AsRef`, `AsMut`, copy values for `Ref`, and negative `No` cases.
