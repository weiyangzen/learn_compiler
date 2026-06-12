# Research: sources/rust/tests/ui/macros/macro-rules-attr.rs

## Purpose
This UI test covers `macro-rules-attr` in the Rust macro test suite, with emphasis on inline diagnostic expectations, feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Local macros: `exported_attr`, `local_attr`.
- Custom macro invocations: `crate::exported_attr`, `exported_attr`, `local_attr`.
- Built-in or standard macros exercised: `compile_error`, `println`, `stringify`.
- Function contexts: `func`, `main`.
- Named items/types: `S`, `Twice`.
- Attributes/directives include `feature(macro_attr)`, `warn(unused)`, `macro_export`, `crate::exported_attr`, `::exported_attr(arguments, key = "value")`, `self::exported_attr(1)`, `self::exported_attr(2)`, `exported_attr`, `exported_attr(arguments, key = "value")`, `exported_attr(1)`, ...`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `compile_error`, `crate::exported_attr`, `exported_attr`, `local_attr`, `println`, `stringify` drive expansion and diagnostic generation.
- The function item(s) `func`, `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.
- Edition-specific parsing is sensitive to fragment specifier and compatibility changes.
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
