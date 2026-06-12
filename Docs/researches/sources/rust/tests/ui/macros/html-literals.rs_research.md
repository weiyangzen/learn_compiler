# Research: sources/rust/tests/ui/macros/html-literals.rs

## Purpose
This UI test covers `html-literals` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: A test of the macro system. Can we do HTML literals?.

## Important APIs/Data Structures
- Local macros: `html`, `parse_node`.
- Custom macro invocations: `html`, `parse_node`.
- Built-in or standard macros exercised: `stringify`, `vec`.
- Function contexts: `main`.
- Named items/types: `HTMLFragment`.
- Attributes/directives include `allow(non_camel_case_types)`, `allow(dead_code)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `html`, `parse_node`, `stringify`, `vec` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- `use` imports: `HTMLFragment::{tag, text}`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- The main risk is losing the precise parser or macro-expansion invariant encoded by this compact regression test.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
