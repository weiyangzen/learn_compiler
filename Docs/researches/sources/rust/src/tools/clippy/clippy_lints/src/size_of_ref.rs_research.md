# Research: sources/rust/src/tools/clippy/clippy_lints/src/size_of_ref.rs

## Purpose

Implements the suspicious `SIZE_OF_REF` lint, detecting `size_of_val` calls whose argument type is a reference to a reference.

## Important APIs/Data Structures

The pass is stateless. It uses `ExprKind::Call`, `basic_res().is_diag_item(sym::mem_size_of_val)`, adjusted expression types, and `peel_and_count_ty_refs` to count nested references.

## Control Flow

`check_expr` matches one-argument `size_of_val`, obtains the argument type, and emits help when the peeled reference count is greater than one.

## Dependencies

Depends on HIR call shapes, type checking, the `mem_size_of_val` diagnostic item, Clippy type utilities, and diagnostics.

## Integration Points

Runs as a late lint and integrates directly with the standard memory API diagnostic item. It does not provide a concrete rewrite because the right dereference level depends on the expression.

## Risks

Reference counting through type adjustments may flag intentional measurement of reference size. The lint deliberately focuses on double-reference arguments, especially accidental `&self` in methods where `self` is already a reference.

## Test/Build Signals

Tests should cover `size_of_val(&self)`, plain values, single references, multiple references, macro expansion behavior, and cases where the function path is imported or fully qualified.
