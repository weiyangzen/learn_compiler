# Research: sources/rust/src/tools/clippy/clippy_lints/src/empty_drop.rs

## Purpose
This module implements `EMPTY_DROP`, a restriction lint that warns on empty `Drop` implementations.

## Important APIs/Data Structures
`EmptyDrop` is a `LateLintPass`. It uses HIR impl inspection and `peel_blocks` to normalize the drop body before checking emptiness.

## Control Flow
`check_item` matches an impl of the lang-item `Drop` trait with exactly one child item. It resolves that child to a function body, peels wrapper blocks, and emits when the body is an empty block with no statements and no tail expression. The hidden suggestion removes the impl.

## Dependencies
The lint depends on rustc HIR impl/body nodes, the `Drop` lang item, Clippy block peeling, and diagnostics with hidden suggestions.

## Integration Points
It runs as a late semantic pass because it must identify the actual `Drop` trait. It complements lints about unnecessary or suspicious destructor behavior.

## Risks
An empty `Drop` impl can intentionally prevent destructuring or serve as a marker, which is why the suggestion is marked maybe incorrect and hidden. Attributes or generated code are not deeply analyzed here.

## Test/Build Signals
Tests should cover empty and non-empty drop bodies, nested empty blocks, comments-only bodies, non-Drop traits named `Drop`, multiple impl items if malformed or generated, and marker-use cases where applicability remains conservative.
