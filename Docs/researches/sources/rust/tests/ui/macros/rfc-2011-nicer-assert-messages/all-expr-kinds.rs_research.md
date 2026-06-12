# Research: sources/rust/tests/ui/macros/rfc-2011-nicer-assert-messages/all-expr-kinds.rs

## Purpose
This UI test covers `all-expr-kinds` in the Rust macro test suite, with emphasis on feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Local macros: `test`, `tests`.
- Custom macro invocations: `test`, `tests`.
- Built-in or standard macros exercised: `assert`, `assert_eq`, `panic`.
- Function contexts: `add`, `main`.
- Named items/types: `Foo`.
- Attributes/directives include `allow(path_statements, unused_allocation)`, `feature(generic_assert)`, `allow(unused_assignments, unused_mut, unused_variables)`, `derive(Clone, Copy, Debug, PartialEq)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `assert`, `assert_eq`, `panic`, `test`, `tests` drive expansion and diagnostic generation.
- The function item(s) `add`, `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Edition-specific parsing is sensitive to fragment specifier and compatibility changes.
- Relative path and expansion-context changes can break include/module resolution.
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
