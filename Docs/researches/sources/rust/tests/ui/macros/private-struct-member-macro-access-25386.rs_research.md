# Research: sources/rust/tests/ui/macros/private-struct-member-macro-access-25386.rs

## Purpose
This UI test covers `private-struct-member-macro-access-25386` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: https://github.com/rust-lang/rust/issues/25386.

## Important APIs/Data Structures
- Local macros: `check_ptr_exist`.
- Custom macro invocations: `check_ptr_exist`.
- Built-in or standard macros exercised: `println`.
- Function contexts: `main`, `new`.
- Named items/types: `CObj`, `Item`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `check_ptr_exist`, `println` drive expansion and diagnostic generation.
- The function item(s) `main`, `new` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- Declared modules/crates in source: `stuff`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
