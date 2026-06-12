# Research: sources/rust/tests/ui/macros/macro-as-fn-body.rs

## Purpose
This UI test covers `macro-as-fn-body` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: // Description - ensure block metavariables can act as valid function bodies; Covered cases: free functions, struct methods, and default trait functions.

## Important APIs/Data Structures
- Local macros: `def_fn`.
- Custom macro invocations: `def_fn`.
- Built-in or standard macros exercised: `println`.
- Function contexts: `bar`, `main`.
- Named items/types: `Baz`, `Foo`, `Qux`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `def_fn`, `println` drive expansion and diagnostic generation.
- The function item(s) `bar`, `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- The main risk is losing the precise parser or macro-expansion invariant encoded by this compact regression test.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
