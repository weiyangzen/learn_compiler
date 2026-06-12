# Research: sources/rust/tests/ui/macros/meta-variable-misuse.rs

## Purpose
This UI test covers `meta-variable-misuse` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Local macros: `bar`, `foo`, `make_plus`, `no_shadow`.
- Custom macro invocations: `a`, `add3`, `b`, `bar`, `c`, `foo`, `m`, `make_plus`, `n`, `no_shadow`.
- Built-in or standard macros exercised: `assert_eq`.
- Function contexts: `main`.
- Attributes/directives include `deny(meta_variable_misuse)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `a`, `add3`, `assert_eq`, `b`, `bar`, `c`, `foo`, `m`, ...` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- The main risk is losing the precise parser or macro-expansion invariant encoded by this compact regression test.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
