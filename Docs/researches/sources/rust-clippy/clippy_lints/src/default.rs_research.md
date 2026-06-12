# Research: sources/rust-clippy/clippy_lints/src/default.rs

## Purpose
This file implements two lints: `DEFAULT_TRAIT_ACCESS`, which prefers `Type::default()` over literal `Default::default()`, and `FIELD_REASSIGN_WITH_DEFAULT`, which detects creating a default struct and immediately assigning fields.

## Important APIs and Data Structures
- `Default { reassigned_linted: FxHashSet<Span> }` tracks default call spans already covered by field-reassignment diagnostics.
- `check_expr` handles direct `Default::default()` calls.
- `check_block` scans consecutive statements after `let mut x = Default::default()`.
- `field_reassigned_by_stmt` recognizes `x.field = rhs`.
- `is_update_syntax_base` prevents linting `Default::default()` used as a struct update base.

## Control Flow
`check_expr` looks for zero-argument calls to the `default_fn` diagnostic item, excludes expansions, automatically derived code, update-syntax bases, explicit `<Foo as Default>::default()`, and proc macros, then suggests the concrete ADT type's `::default()`. `check_block` searches statements for bindings initialized with a default-equivalent expression, verifies the ADT is an accessible struct without problematic non-exhaustive fields and with safe drop/copy behavior, then gathers consecutive field assignments that do not reference the original binding. It emits a note suggesting a struct initializer with optional `..Default::default()`.

## Dependencies
The file uses Clippy diagnostics, snippets, default-expression detection, proc-macro detection, automatic derive checks, name containment checks, and type utilities for `Copy` and `Drop`. Rustc dependencies include HIR blocks, expressions, patterns, statements, struct update syntax, ADT types, visibility, and spans.

## Integration Points
The pass is registered for both lints. Its state connects the two diagnostics by suppressing `DEFAULT_TRAIT_ACCESS` on spans already reported through `FIELD_REASSIGN_WITH_DEFAULT`.

## Risks
Struct initializer suggestions must preserve semantics around visibility, drop order, non-exhaustive fields, repeated field assignment, generic arguments, and assignments that refer back to the binding. The `DEFAULT_TRAIT_ACCESS` suggestion uses unspecified applicability because path rendering and type clarity can be imperfect.

## Test and Build Signals
Tests should cover plain defaults, explicit qualified defaults, derived code, proc macros, struct update syntax, immediate field assignments, repeated assignments, generic structs, inaccessible fields, non-exhaustive fields, drop types, and assignments referencing the original binding. Build signals include rustc HIR changes to struct expressions and default diagnostic items.
