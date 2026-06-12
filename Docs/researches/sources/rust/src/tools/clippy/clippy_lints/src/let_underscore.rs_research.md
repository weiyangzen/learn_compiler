# Research: sources/rust/src/tools/clippy/clippy_lints/src/let_underscore.rs

## Purpose
This file implements four lints around non-binding `let _ = expr`: futures that are never awaited, synchronization guards dropped immediately, ignored `#[must_use]` results, and untyped underscore lets. The goal is to expose silent discard patterns that are often accidental.

## Important APIs/Data Structures
The pass is `LetUnderscore`. It inspects `LetStmt` with `PatKind::Wild` and normal local source. It uses type walking to find `parking_lot` guard ADTs, trait implementation checks for the `Future` lang item, must-use helpers, `IsSuggestable` for type annotations, and proc-macro filtering for untyped suggestions.

## Control Flow
`check_local` filters to normal `let _` statements with an initializer outside external macros. It first reports the most specific semantic problem in priority order: synchronization guard, future, must-use type, must-use function call. Independently, if the binding uses default binding modes and has no type annotation, it checks that the initializer type is suggestable and not proc-macro generated, then reports `LET_UNDERSCORE_UNTYPED` with a help span after the wildcard.

## Dependencies
Dependencies include HIR local statements, type walking, lang items, Clippy path matching for `parking_lot`, must-use utilities, proc-macro detection, and diagnostic span construction.

## Integration Points
`lib.rs` registers `LetUnderscore` as a late pass. Rustc has a separate `let_underscore_lock` lint for standard locks; this file covers `parking_lot` guards and broader Clippy-specific cases.

## Risks
The untyped lint can overlap with the semantic lints, by design. Guard detection depends on configured Clippy paths for `parking_lot`. Suggesting type annotations for unnameable types is avoided through `IsSuggestable`.

## Test/Build Signals
Tests should cover futures, parking-lot mutex/rwlock guards, must-use types and functions, typed versus untyped underscores, `_ = expr` without `let`, unnameable types, and macro/proc-macro filtering. Build signals include future lang item resolution and type walk coverage.
