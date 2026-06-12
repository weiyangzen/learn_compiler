# Research: sources/rust/tests/ui/macros/missing-derive-1.rs

## Purpose
This UI test covers `missing-derive-1` in the Rust macro test suite, with emphasis on inline diagnostic expectations. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: derive macros imported and used.

## Important APIs/Data Structures
- Function contexts: `main`.
- Named items/types: `A`, `B`, `C`, `D`.
- Attributes/directives include `serde(untagged)`, `serde(untagged)`, `sede(untagged)`, `derive(Serialize, Deserialize)`, `serde(untagged)`.

## Control Flow
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.
- Inline `//~` annotations pin expected errors, warnings, or labels to specific expansion sites.

## Dependencies
- `use` imports: `serde::{Serialize, Deserialize}`.
- External crates declared in source: `serde`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Diagnostic span or wording drift can fail the inline UI expectations even when compiler behavior is otherwise close.

## Test/Build Signals
- Inline `//~` annotations are the local diagnostic signal checked by compiletest.
