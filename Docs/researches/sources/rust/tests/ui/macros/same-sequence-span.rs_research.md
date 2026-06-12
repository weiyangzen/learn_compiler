# Research: sources/rust/tests/ui/macros/same-sequence-span.rs

## Purpose
This UI test covers `same-sequence-span` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: Regression test for issue #62831: Check that multiple sequences with the same span in the; left-hand side of a macro definition behave as if they had unique spans, and in particular that.

## Important APIs/Data Structures
- Local macros: `manual_foo`.
- Custom macro invocations: `proc_macro_sequence::make_foo`.
- Function contexts: `main`.
- Attributes/directives include `allow(unused_macros)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `proc_macro_sequence::make_foo` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- External crates declared in source: `proc_macro_sequence`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
