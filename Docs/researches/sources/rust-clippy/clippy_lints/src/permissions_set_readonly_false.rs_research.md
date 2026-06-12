# Research: sources/rust-clippy/clippy_lints/src/permissions_set_readonly_false.rs

## Purpose
Warns on `std::fs::Permissions::set_readonly(false)`, which can make files world-writable on Unix.

## Important APIs/Data Structures
Defines `PERMISSIONS_SET_READONLY_FALSE` and `PermissionsSetReadonlyFalse`.

## Control Flow
`check_expr` matches method calls named `set_readonly`, requires one literal `false` argument, and verifies the receiver type is the `FsPermissions` diagnostic item before emitting notes/help.

## Dependencies
Uses `MaybeDef`, symbols, `LitKind::Bool`, HIR method calls, type checking, and `span_lint_and_then`.

## Integration Points
Standalone late lint pass.

## Risks
The lint is platform-motivated but not target-gated in this file. It only catches literal `false`, not constants evaluating to false.

## Test/Build Signals
Tests should cover literal false, true exclusion, constants, wrong receiver types, method name collisions, and diagnostic notes.
