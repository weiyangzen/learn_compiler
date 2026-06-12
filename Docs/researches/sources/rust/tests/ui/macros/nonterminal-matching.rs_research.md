# Research: sources/rust/tests/ui/macros/nonterminal-matching.rs

## Purpose
This UI test covers `nonterminal-matching` in the Rust macro test suite, with emphasis on inline diagnostic expectations, feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: Check that we are refusing to match on complex nonterminals for which tokens are; unavailable and we'd have to go through AST comparisons..

## Important APIs/Data Structures
- Local macros: `bar`, `foo`.
- Custom macro invocations: `bar`, `complex_nonterminal`, `foo`, `n`, `simple_nonterminal`.
- Function contexts: `main`.
- Named items/types: `S`.
- Attributes/directives include `feature(decl_macro)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `bar`, `complex_nonterminal`, `foo`, `n`, `simple_nonterminal` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Relative path and expansion-context changes can break include/module resolution.
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
