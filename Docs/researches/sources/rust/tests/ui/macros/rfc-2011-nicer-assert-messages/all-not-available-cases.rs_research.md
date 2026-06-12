# Research: sources/rust/tests/ui/macros/rfc-2011-nicer-assert-messages/all-not-available-cases.rs

## Purpose
This UI test covers `all-not-available-cases` in the Rust macro test suite, with emphasis on feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations. Local comments indicate: Has Copy but does not have Debug; Does not have Copy but has Debug.

## Important APIs/Data Structures
- Custom macro invocations: `common::test`.
- Function contexts: `main`.
- Named items/types: `CopyNoDebug`, `NoCopyDebug`, `NoCopyNoDebug`.
- Attributes/directives include `feature(generic_assert)`, `derive(Clone, Copy, PartialEq)`, `derive(Debug, PartialEq)`, `derive(PartialEq)`.

## Control Flow
- Macro invocations such as `common::test` drive expansion and diagnostic generation.
- The function item(s) `main` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- External crates declared in source: `common`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
