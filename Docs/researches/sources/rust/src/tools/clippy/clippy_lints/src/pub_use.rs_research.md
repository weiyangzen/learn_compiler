# Research: sources/rust/src/tools/clippy/clippy_lints/src/pub_use.rs

## Purpose

Implements a restriction lint against `pub use`, encouraging public items to live directly in public modules.

## Important APIs/Data Structures

`PubUse` is an `EarlyLintPass`. `check_item` matches AST use items with public visibility.

## Control Flow

During early item traversal, the pass filters `ItemKind::Use`, checks `VisibilityKind::Public`, and emits PUB_USE with help to move the exported item to a public module.

## Dependencies

Depends on rustc AST item and visibility kinds, early lint context, and Clippy diagnostics.

## Integration Points

Standalone early pass because it only needs syntactic item visibility.

## Risks

The lint is intentionally policy-based and does not distinguish deliberate re-export APIs from accidental exports.

## Test/Build Signals

Signals include UI tests for `pub use`, private `use`, restricted visibility forms if covered, nested modules, and help text.
