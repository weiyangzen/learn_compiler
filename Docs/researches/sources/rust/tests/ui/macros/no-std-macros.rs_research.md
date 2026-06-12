# Research: sources/rust/tests/ui/macros/no-std-macros.rs

## Purpose
This UI test covers `no-std-macros` in the Rust macro test suite, with emphasis on macro expansion behavior. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Local macros: `foo`.
- Custom macro invocations: `foo`.
- Built-in or standard macros exercised: `crate::core::assert`, `crate::core::assert_eq`.
- Function contexts: `foo`.
- Attributes/directives include `no_std`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `crate::core::assert`, `crate::core::assert_eq`, `foo` drive expansion and diagnostic generation.
- The function item(s) `foo` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Edition-specific parsing is sensitive to fragment specifier and compatibility changes.
- Name resolution and hygiene regressions may appear only through expanded spans or `$crate` rewriting.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
