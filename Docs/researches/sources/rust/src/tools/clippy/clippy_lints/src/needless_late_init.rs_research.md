# Research: sources/rust/src/tools/clippy/clippy_lints/src/needless_late_init.rs

## Purpose
Detects locals declared without an initializer and then initialized by a direct assignment, complete `if/else`, or normal `match` that can be rewritten as an initialized `let`.

## Important APIs/data structures
The file declares `NEEDLESS_LATE_INIT` and implements `NeedlessLateInit` as a late lint. `LocalAssign` captures the assigned local `HirId`, RHS span, and assignment span. `Usage` records the first later statement/expression that uses the binding and whether a semicolon must be inserted.

## Control flow
`check_local` filters to normal immutable binding patterns without initializers inside a block. `first_usage` scans following statements until the binding is used, stopping before ordered-drop hazards. `check` handles direct assignment, branch, and match forms, using `assignment_suggestions` to remove assignment syntax from branch bodies.

## Dependencies
Uses HIR nodes, Clippy source snippets, `is_local_used`, expression visitors, `needs_ordered_drop`, rustc diagnostics, and `Applicability`.

## Integration points
Runs after type checking and relies on HIR parent relationships, type information for unit/never branches, and source spans for multipart rustfix suggestions.

## Risks
The lint is intentionally conservative around macro expansions, `let` conditions, nested assignments in candidate blocks, and drop order. Multipart suggestions have downgraded applicability when rustfix cannot safely apply all edits.

## Test/build signals
UI tests should cover direct assignment, `if/else`, `match`, never arms, semicolon insertion, macros, ordered-drop blockers, and rustfix output.
