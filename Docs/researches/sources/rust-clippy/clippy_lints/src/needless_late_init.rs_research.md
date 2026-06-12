# Research: sources/rust-clippy/clippy_lints/src/needless_late_init.rs

## Purpose
Detects local bindings declared without an initializer and then initialized by a direct assignment, `if`, or `match` that can be rewritten as a single initialized `let`.

## Important APIs/Data Structures
Registers `NEEDLESS_LATE_INIT` through `declare_clippy_lint!` and `NeedlessLateInit`. `LocalAssign` records assignment target, RHS span, and full assignment span. `Usage` records the first statement/expression using the binding and whether an added semicolon is needed.

## Control Flow
`check_local` filters to normal immutable binding patterns with no initializer inside a block. `first_usage` finds the first later statement that uses the binding, stopping before ordered-drop hazards. `check` handles direct assignment, full `if/else`, and normal `match` forms, then builds multipart suggestions that remove the original `let`, prepend a new initializer, and strip branch assignments.

## Dependencies
Uses Clippy source helpers, HIR visitors, local-use detection, `needs_ordered_drop`, `MaybeResPath`, and rustc diagnostics spans.

## Integration Points
Runs as a late lint over HIR locals and depends on typeck to reject non-unit branches, never-type-only paths, and ordered drop-sensitive rewrites.

## Risks
Rustfix multipart suggestions are downgraded when multiple edits are involved. Drop order, `let` conditions, macro expansions, and unrelated assignments inside candidate blocks are deliberately conservative false-negative points.

## Test/Build Signals
UI tests should cover direct assignment, branch rewrites, match arms, never arms, semicolon insertion, drop-order blockers, macros, and rustfix applicability.
