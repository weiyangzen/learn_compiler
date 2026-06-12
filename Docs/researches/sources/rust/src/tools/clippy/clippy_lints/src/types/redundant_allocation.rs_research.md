# Research: sources/rust/src/tools/clippy/clippy_lints/src/types/redundant_allocation.rs

## Purpose
This helper detects redundant allocation layers such as `Box<&T>`, `Rc<Box<T>>`, `Arc<Rc<T>>`, or nested identical smart pointers.

## Important APIs/Data Structures
The entry point is `pub(super) fn check(cx, hir_ty, qpath, def_id) -> bool`. It uses `utils::match_borrows_parameter` to catch pointer-to-borrow forms and then inspects nested `Box`, `Rc`, and `Arc` generic arguments.

## Control Flow
The helper identifies the outer allocation type. It first lints outer smart pointers over references. If not, it extracts the inner type, verifies it is another supported allocation type, extracts the innermost type, rejects unsized or escaping-bound types, and emits either a direct suggestion for identical nested pointers or a help-only diagnostic for mixed pointer families.

## Dependencies
It depends on diagnostic names, the `Box` lang item, HIR generic extraction, `lower_ty`, sizedness checks, type-visitable checks, source snippets, and the local `types/utils.rs` helper.

## Integration Points
The parent `Types` pass invokes it for non-body path types when type changes are allowed. It relies on the parent not running it on local body types because it lowers inner types and assumes signature/type-position semantics.

## Risks
Suggestions can be semantically sensitive because allocation families differ in ownership and sharing semantics. The helper avoids unsized inner types because removing a layer can change fat/thin pointer representation.

## Test/Build Signals
Tests should cover borrowed generic arguments, same-family nesting, mixed-family nesting, unsized inner types, generics with escaping bound vars, snippets, and public API gating. Build risk includes rustc type lowering and diagnostic-name changes.
