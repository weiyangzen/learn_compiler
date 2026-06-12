# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/iter_overeager_cloned.rs

## Purpose
Implements lints for redundant or overly early `.cloned()` calls in iterator chains. It can remove `.cloned()`, move it later, or adjust closure patterns.

## Important APIs/Data Structures
`Op` models the correction strategy: `RmCloned`, `NeedlessMove`, `FixClosure`, or `LaterCloned`. `MoveDelegate` implements rustc's expression-use visitor to detect moved closure parameters.

## Control Flow
`check` verifies both the outer method and `.cloned()` are `Iterator` methods, obtains the cloned receiver item type, and requires it to be a non-`Copy` reference. Some operations additionally require the item type to implement `IntoIterator`. For `NeedlessMove`, it analyzes closure use to avoid moving mutable or consumed parameters. It then emits either `REDUNDANT_ITER_CLONED` or `ITER_OVEREAGER_CLONED` with operation-specific suggestions.

## Dependencies
Uses Clippy diagnostics, snippets, trait implementation checks, copy detection, closure visitors, HIR capture metadata, and rustc expression-use analysis.

## Integration Points
Called from broader method-chain recognition for clone-related iterator patterns. It shares lint declarations from the parent methods module.

## Risks
Closure capture and move analysis are subtle. Incorrect classification could suggest moving `.cloned()` past code that needs owned values. The implementation conservatively rejects mutable bindings, moved parameters, and move closures that capture the parameter by value.

## Test/Build Signals
Tests should cover `count`, `map`, `for_each`, `filter`, `find`, `skip`, `take`, nested move closures, mutable patterns, `Copy` items, and `IntoIterator`-requiring downstream methods.
