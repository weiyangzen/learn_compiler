# Research: sources/rust/tests/ui/macros/macro-rules-derive.rs

## Purpose
This UI test covers `macro-rules-derive` in the Rust macro test suite, with emphasis on feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Local macros: `MyExportedDerive`, `MyLocalDerive`, `MyTrait`.
- Custom macro invocations: `MyExportedDerive`, `MyLocalDerive`, `crate::MyExportedDerive`.
- Built-in or standard macros exercised: `println`, `stringify`.
- Function contexts: `main`, `name`.
- Named items/types: `MyGlobalType`, `MyLocalType`, `MyTrait`, `_S1`, `_S2`, `_S3`, `_Twice1`, `_Twice2`, `_Twice3`.
- Attributes/directives include `feature(macro_derive)`, `macro_export`, `derive(MyTrait)`, `derive(crate::MyExportedDerive)`, `derive(crate::MyExportedDerive, crate::MyExportedDerive)`, `derive(MyExportedDerive)`, `derive(MyExportedDerive, MyExportedDerive)`, `derive(MyLocalDerive)`, `derive(MyLocalDerive, MyLocalDerive)`, `derive(MyTrait)`.

## Control Flow
- Local `macro_rules!` definitions are parsed before the invocations that exercise matcher, fragment, hygiene, or expansion behavior.
- Macro invocations such as `MyExportedDerive`, `MyLocalDerive`, `crate::MyExportedDerive`, `println`, `stringify` drive expansion and diagnostic generation.
- The function item(s) `main`, `name` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
