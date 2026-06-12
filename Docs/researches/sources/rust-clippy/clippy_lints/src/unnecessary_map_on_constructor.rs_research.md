# Research: sources/rust-clippy/clippy_lints/src/unnecessary_map_on_constructor.rs

## Purpose
Defines `UNNECESSARY_MAP_ON_CONSTRUCTOR`, detecting `Some(x).map(f)`, `Ok(x).map(f)`, and `Err(x).map_err(f)` forms.

## Important APIs/Data Structures
`UnnecessaryMapOnConstructor` implements expression checking directly.

## Control Flow
The pass matches method calls on `Option` or `Result`, requires the map function argument to be a path, extracts the constructor call and its argument, verifies constructor/method compatibility, then suggests applying the function inside the constructor.

## Dependencies
Uses HIR method/call/path forms, type diagnostic names, constructor parent resolution, source snippets, and `span_lint_and_sugg`.

## Integration Points
Registered as a late expression lint.

## Risks
Only path function arguments are handled; closures and complex expressions are skipped. Expansion checks avoid suggesting rewrites across macro-generated spans.

## Test/Build Signals
Test `Some(...).map(f)`, `Ok(...).map(f)`, `Err(...).map_err(f)`, mismatched methods, closures, macro spans, and multi-argument constructors where only the first argument matters.
