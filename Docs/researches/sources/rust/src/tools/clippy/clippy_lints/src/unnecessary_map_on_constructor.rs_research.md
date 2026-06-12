# Research: sources/rust/src/tools/clippy/clippy_lints/src/unnecessary_map_on_constructor.rs

## Purpose
This lint detects `map` or `map_err` calls directly on `Option`/`Result` constructors and suggests applying the function before constructing the wrapper.

## Important APIs/Data Structures
The pass is `UnnecessaryMapOnConstructor`. The logic lives in `check_expr`, which matches method calls and constructor call receivers.

## Control Flow
The pass skips macro expansions, matches `recv.map(function_path)` or `recv.map_err(function_path)`, verifies the receiver type is `Option` or `Result`, extracts constructor calls like `Some(arg)`, `Ok(arg)`, or `Err(arg)`, checks that the method matches the constructor, and suggests `Constructor(function(arg))`.

## Dependencies
It depends on HIR method call shapes, type diagnostic names for `Option` and `Result`, path snippets with applicability, and Clippy diagnostics.

## Integration Points
This standalone `LateLintPass` catches expression-level simplifications independent of other constructor lints.

## Risks
It only handles mapping function paths, not closures or complex callables. Suggestion correctness depends on snippets and on constructor/function evaluation semantics being equivalent for the matched simple shape.

## Test/Build Signals
Tests should cover `Some(...).map(fn)`, `Ok(...).map(fn)`, `Err(...).map_err(fn)`, mismatched `Err.map`, closures skipped, macro spans, and constructor argument snippets. Build risk is low.
