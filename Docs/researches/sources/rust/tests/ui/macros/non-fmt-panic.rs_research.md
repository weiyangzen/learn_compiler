# Research: sources/rust/tests/ui/macros/non-fmt-panic.rs

## Purpose
This UI test covers `non-fmt-panic` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: ! The non_fmt_panics lint detects panic!(..) invocations where; ! the first argument is not a formatting string..

## Important APIs/Data Structures
- Local macros: `a`, `panic`.
- Custom macro invocations: `a`, `fancy_panic::fancy_panic`.
- Built-in or standard macros exercised: `assert`, `concat`, `core::panic`, `debug_assert`, `format`, `panic`, `std::panic`, `unreachable`.
- Function contexts: `a`, `b`, `c`, `d`, `main`.
- Attributes/directives include `allow(unreachable_code)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `a`, `assert`, `concat`, `core::panic`, `debug_assert`, `fancy_panic::fancy_panic`, `format`, `panic`, ...` drive expansion and diagnostic generation.
- The function item(s) `a`, `b`, `c`, `d`, `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- External crates declared in source: `fancy_panic`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Edition-specific parsing is sensitive to fragment specifier and compatibility changes.
- Format machinery changes can alter both expansion temporaries and parser diagnostics.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
