# Research: sources/rust/tests/ui/macros/macro-pub-matcher.rs

## Purpose
This UI test covers `macro-pub-matcher` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Local macros: `vis_parse_struct`, `vis_passthru`.
- Custom macro invocations: `vis_parse_struct`, `vis_passthru`.
- Function contexts: `main`.
- Named items/types: `definition`.
- Attributes/directives include `allow(dead_code, unused_imports, unused_macro_rules)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `vis_parse_struct`, `vis_passthru` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- Declared modules/crates in source: `with_pub`, `without_pub`, `with_pub_restricted`, `with_crate`, `garden`, `with_pub_restricted_path`, `test_struct`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Relative path and expansion-context changes can break include/module resolution.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
