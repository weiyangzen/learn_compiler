# Research: sources/rust/tests/ui/macros/rfc-2011-nicer-assert-messages/non-consuming-methods-have-optimized-codegen.rs

## Purpose
This UI test covers `non-consuming-methods-have-optimized-codegen` in the Rust macro test suite, with emphasis on feature-gated syntax. It is intentionally small and encodes a regression or parser/expansion rule through source-level directives and inline expectations.

## Important APIs/Data Structures
- Built-in or standard macros exercised: `assert`.
- Function contexts: `addr_of`, `arbitrary_consuming_method_for_demonstration_purposes`, `binary`, `main`, `unary`.
- Attributes/directives include `feature(core_intrinsics, generic_assert)`.

## Control Flow
- Macro invocations such as `assert` drive expansion and diagnostic generation.
- The function item(s) `addr_of`, `arbitrary_consuming_method_for_demonstration_purposes`, `binary`, `main`, `unary` provide expression, item, or runtime contexts for those macro expansions.

## Dependencies
- No explicit source-level dependencies beyond the Rust compiler test harness and standard/prelude macro environment.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui/macros` fixture, with behavior validated by source-level directives and inline annotations where present.
- Exercises parser, macro expansion, name resolution, diagnostics, edition handling, or built-in macro lowering rather than providing production library code.

## Risks
- Edition-specific parsing is sensitive to fragment specifier and compatibility changes.
- Nightly feature gates or internal features may need synchronized gate diagnostics.

## Test/Build Signals
- Primary signal is compiletest success for this UI fixture under the default test configuration.
