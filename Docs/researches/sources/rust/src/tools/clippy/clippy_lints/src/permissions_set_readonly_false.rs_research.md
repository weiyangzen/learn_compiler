# Research: sources/rust/src/tools/clippy/clippy_lints/src/permissions_set_readonly_false.rs

## Purpose

Warns on `std::fs::Permissions::set_readonly(false)`, which can make files world-writable on Unix.

## Important APIs/Data Structures

`PermissionsSetReadonlyFalse` is a late lint pass. `check_expr` matches method calls named `set_readonly` with a single boolean literal `false` argument on a receiver typed as `FsPermissions`.

## Control Flow

The pass filters HIR method-call expressions, checks the literal argument, verifies the method name and receiver diagnostic item, then emits a warning with a Unix-specific note and a help link to `PermissionsExt`.

## Dependencies

Depends on HIR method calls, AST boolean literals, diagnostic item `FsPermissions`, Clippy symbols, and diagnostics.

## Integration Points

Standalone late pass. It relies on type checking so unrelated `set_readonly(false)` methods are ignored.

## Risks

The note is Unix-specific but the lint is emitted generally because cross-platform code may run on Unix. Nonliteral false expressions are not detected.

## Test/Build Signals

Signals include UI tests for direct false literals, true/nonliteral arguments, non-Permissions receivers, and diagnostic notes.
